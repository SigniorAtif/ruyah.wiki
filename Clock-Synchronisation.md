# Clock Synchronisation

`lib/sync/clock.ts`. The one file in the app allowed to call `Date.now()`.

Everything in ruyah is scheduled against a shared timeline: a command says
"start at instant T", and both sides have to agree what instant T is. Two
machines' clocks differ — by seconds, sometimes by minutes — so the difference
has to be measured and corrected.

**Timezones are not involved and never will be.** `Date.now()` is epoch
milliseconds: the same number on both machines at the same instant, wherever
they are. Any timezone handling here would be a bug.

## The four-stamp estimate

Each sample is one ping and one answer, carrying four timestamps:

```
  t0   we sent          (our clock)
  t1   they received    (their clock)
  t2   they replied     (their clock)
  t3   we received      (our clock)
```

```mermaid
sequenceDiagram
    participant A as Us
    participant B as Them (or the relay)
    A->>B: ping {t0}
    Note over B: t1 = receipt
    Note over B: processing
    Note over B: t2 = dispatch
    B->>A: pong {t0, t1, t2}
    Note over A: t3 = receipt
```

From those:

```
rtt    = (t3 - t0) - (t2 - t1)
offset = ((t1 - t0) + (t2 - t3)) / 2
```

`rtt` subtracts the responder's own processing time rather than splitting it,
because that time is spent entirely on one leg. `offset` is the mean of the two
legs. The two forms agree when `t2 === t1`, which is what an older responder
that sends no `t2` degrades to.

**What this cannot see** is asymmetry in the path itself. If one direction is
slower than the other by D, every estimate is wrong by D/2, and no amount of
sampling reveals it. This is why the network simulator splits its injected
latency across both directions: an outbound-only delay is the pathological case,
not a realistic one.

## A burst, not a sample

One sample is worthless — a single queued packet ruins it. Each measurement is a
**burst**: `SAMPLE_COUNT` (7) pings, `SAMPLE_SPACING_MS` (120ms) apart, then
`BURST_TIMEOUT_MS` (3s) of waiting for stragglers.

From the samples that came back:

- **The offset comes from the single fastest round trip**, not from a median.
  Queueing only ever *adds* delay, and it adds it to one leg at a time — so a
  slow sample is one whose two legs disagreed, which is exactly the error that
  halving the RTT cannot absorb. The fastest sample is the least contaminated.
  This is NTP's minimum-delay rule. A median would average the clean sample
  together with the biased ones.
- **The reported RTT is the median of the fastest half.** It feeds the play lead
  and the jitter deadband, where a typical figure is wanted rather than a best
  case.

```mermaid
flowchart TD
    burst["burst of 7 pings"] --> got{"any answers?"}
    got -- no --> loss1["record 100% loss<br/>retry in 2s"]
    got -- yes --> sort["sort samples by rtt"]
    sort --> off["offset := fastest sample's offset"]
    sort --> rtt["rtt := median of the fastest half"]
    off --> first{"first estimate?"}
    first -- yes --> apply["apply whole"]
    first -- no --> smooth["offset += 0.25 x (new - current)"]
    smooth --> dis{"disagreement > 25ms?"}
    dis -- yes --> fast["next burst in 3s"]
    dis -- no --> slow["next burst in 30s"]
```

## Smoothing, and why it is not a step

The first estimate is applied whole. Every later one moves the current estimate
a quarter of the way (`SMOOTHING = 0.25`). The offset must never jump: every
scheduled `executeAt` is expressed in the shared timeline, so a step change
teleports all of them at once.

The cost is that a path which genuinely moves takes several bursts to converge —
at the normal 30s cadence, two minutes of being measurably wrong. So a burst
that disagrees with the current estimate by more than `DISAGREEMENT_MS` (25ms)
switches the cadence to `CONVERGING_INTERVAL_MS` (3s) until it settles. Measure
more often; never move faster.

## Which clock is the shared one

```mermaid
flowchart LR
    subgraph peer["Peer mode (MockTransport)"]
        pa["Authority<br/>offset = 0, its clock IS the timeline"]
        pb["Follower<br/>applies its offset to reach A"]
        pb --> pa
    end
    subgraph server["Server mode (real relay)"]
        sa["Authority<br/>applies its own offset"]
        sr["Relay clock<br/>the fixed reference"]
        sb["Follower<br/>applies its own offset"]
        sa --> sr
        sb --> sr
    end
```

**Peer mode** (Phase 1, two windows over `BroadcastChannel`): the two clients
ping each other and the *authority's* raw clock is the shared timeline. The
authority applies no offset at all. If both sides added their own offset to
their own clock they would swap timelines rather than meet — A would report B's
clock and B would report A's, leaving them twice the skew apart, which is worse
than doing nothing.

**Server mode** (everything real): each client pings the relay, which stamps
receipt and dispatch, and *both* sides align to that one fixed reference. Here
the authority is purely a correction role — it still never adjusts its own
playback, but its clock is no more privileged than the follower's, so it applies
its own offset like anyone else.

Getting this wrong is silent: a server-mode authority that skipped its offset
would sit on its own unshifted clock while the follower sat on the relay's,
leaving them the full skew apart — the exact failure the estimate exists to
remove. `referenceIsSelf()` returns true in exactly one case: the peer-mode
authority.

## Answering a ping

In peer mode, an incoming `ping` is answered with **raw** clock stamps, never
`syncedNow()`. Answering with a corrected stamp would fold our own estimate into
the peer's, and the loop would run away. Both stamps are taken inside the
handler, so the pair also carries whatever the handler itself cost, which the
requester then subtracts.

In server mode the relay terminates ping and pong and never forwards either, so
a `ping` arriving at a client is not ours to answer — it is consumed and
dropped. Answering it would put a client stamp on the wire where only relay
stamps belong.

## Loss, measured for free

A burst sends a known number of pings and counts what comes back, which makes it
a loss probe at no extra cost. The last `LOSS_WINDOW` (5) bursts are averaged
into `lossRate`.

[Liveness](Playback-Engine#liveness) needs this. Its dropout limit is otherwise
a fixed bet that a couple of heartbeats survive the link — a bet that loses
constantly on a lossy one, declaring a peer gone who is merely hard to hear.
Each side also reports its own loss in every heartbeat, so both sides can size
against the worse of the two links.

## Reset on reconnect

After a reconnect the old offset is stale and the path may have changed
entirely, so `reset()` drops the estimate, the RTT window and the loss window.
The next burst is then applied whole rather than smoothed into a dead estimate.

## What the transport exposes

| Member | Meaning |
|---|---|
| `syncedNow()` | Epoch ms on the shared timeline. The only clock the rest of the app may read |
| `offsetMs` | Correction applied to our raw clock. Always 0 for a peer-mode authority |
| `hasEstimate` | False until the first burst lands |
| `rttMs` | Median of the fastest half of the last burst |
| `rttStdDevMs` | Spread over the last 20 RTTs; drives the drift deadband |
| `lossRate` | Fraction of pings unanswered over the last 5 bursts |

See [Constants](Constants#clock-libsyncclockts) for every value and the
reasoning behind it, and [Testing](Testing) for how the estimate is exercised
against a simulated link.

# Playback Engine

`lib/player/engine.ts`. It owns the `<video>` element; nothing else touches it.

Three jobs: execute commands at an agreed instant, keep the two films from
drifting apart, and notice when the other person is gone.

Rules this file obeys without exception:

- `Date.now()` is never called here. The only time source is
  `transport.syncedNow()`.
- No timezone, no date parsing, no date library. Epoch integers only.
- Components call this class; they never reach past it to the element.

## Scheduled commands

A command carries the position it is about and `executeAt`, an instant on the
shared timeline. Both sides act at that instant.

```mermaid
sequenceDiagram
    participant A as Engine A
    participant B as Engine B
    A->>A: executeAt = syncedNow() + lead
    A->>B: {play, position, executeAt}
    Note over B: arrives with lead - latency to spare
    par at executeAt
        A->>A: start
        B->>B: start
    end
```

The lead has to outrun the link. It is **measured, not guessed**:

```
lead = clamp(PLAY_LEAD_MIN_MS,
             max(our rtt, their rtt) + 2 x rtt stddev + PLAY_LEAD_MARGIN_MS,
             PLAY_LEAD_MAX_MS)
```

- `max(ours, theirs)`, because a command travels sender → relay → peer, and our
  own round trip only describes the first leg. Their RTT arrives piggybacked on
  every heartbeat.
- Two standard deviations of jitter, so a slow packet still lands inside the
  window.
- The ceiling is 1.5s, not the 600ms it once was: any link slower than the
  ceiling delivers commands *after* their own `executeAt`, and the peer then
  starts late with nothing to correct it until the next pause.

A seek uses `max(SCHEDULE_LEAD_MS, playLead)` — never shorter than 500ms, but
allowed to grow with the link.

The last stretch of the wait is spun on `requestAnimationFrame` against
`syncedNow()`, because `setTimeout` drifts tens of milliseconds under load.
Outside the final `SPIN_WINDOW_MS` (100ms) it is an ordinary timer. In a
background tab, where rAF is throttled to nothing, it falls back to an 8ms
timeout.

## The differential resume

The hardest part of the system, and the one that makes pausing pleasant.

When two people pause, they stop at slightly different positions — a pause is
not scheduled (see below), so each stops where the command found them. At the
next play, that difference has to disappear **without a seek**.

```mermaid
flowchart TD
    play["someone presses play"] --> anchor["position P = min(my position, their projected position)"]
    anchor --> lead["executeAt = now + lead"]
    lead --> mine{"my lead = my position - P"}
    mine -- "0 (I am the behind one)" --> start0["start at executeAt"]
    mine -- "&le; 2s" --> wait["start at executeAt + my lead<br/>(frozen frame, no seek)"]
    mine -- "&gt; 2s" --> back["seek BACK to P, start at executeAt"]
```

- **P is a `min()`, always.** Nobody can start early; waiting is only available
  to whoever is ahead. A `max()` or a midpoint would command the behind client
  *forward* over footage they have not seen.
- **The ahead client waits out the difference.** It sits on a frozen frame for
  exactly as long as it is ahead, and the two then run together. Nothing seeks,
  nothing is skipped, and the cost is a still frame nobody notices.
- **Past `MAX_DIFFERENTIAL_WAIT_MS` (2s)** a frozen frame reads as broken, so
  the ahead client seeks *backward* to the anchor. Never the other direction.
- **A peer position older than `PEER_FRESH_MS` (5s)** is a guess, not a fact, so
  it is ignored and the play anchors on our own position alone.

Before any of this the engine restores `playbackRate` to its base. A rate left
sitting at 0.98 from an in-flight nudge would corrupt the lead arithmetic.

## Pause

A pause carries **no** `executeAt`. Waiting out a lead before stopping would
mean playing on past the moment the person decided to stop, which is the one
thing a pause button must never do.

So the two sides land on slightly different positions. That is expected, and the
differential resume absorbs it for free. "Fixing" it with a corrective seek
would be a visible rewind that buys nothing.

An arriving pause also records the peer's exact position and marks them stopped
— otherwise the projection below keeps advancing a peer who stopped minutes ago,
and that poisons the `min()` anchor at the next resume.

## Seeks

A seek is authoritative for both sides: same position, same instant, no
differential. It carries `wasPlaying`, so one command does both jobs — seeking
while paused still syncs position.

**Arrow keys coalesce.** Holding or tapping a key accumulates a target locally
and sends one command `SEEK_COALESCE_MS` (250ms) after the last keystroke.
Without this, each keystroke is a scheduled command that cancels the previous
one's pending action and arms a 2s drift cooldown, so a burst leaves the pair
fighting over positions that no longer exist. The reported delta is measured
from where the burst started, so six taps of 5s read as 30s rather than 29.4s.

A seek still coalescing when play or pause is pressed is *folded into* that
command rather than racing it: two commands would have the second cancel the
first's pending action, and the seek would silently never land.

## Anti-echo

Every programmatic write to the element — `currentTime`, `play()`, `pause()` —
is preceded by a suppression window of `SUPPRESS_MS` (250ms). The element fires
`seeked`, `play` and `pause` events for our own writes exactly as it does for
the person's, and without the window each executed command would be rebroadcast
as a fresh one, bouncing the pair between two positions forever.

Outside the window the same events are genuine: a keyboard media key, a native
scrub. Those are routed back through the scheduled path — the engine pauses,
then re-enters through `play()`, so the pair never starts unilaterally.

## Drift

Every `HEARTBEAT_INTERVAL_MS` (3s) each side sends `{position, playing, at, rttMs, lossRate}`.

On receipt the peer position is **projected forward**, never used raw: "I was at
P at time T" means the same thing whether it arrives in 40ms or 900ms.

```
drift = my position - projected peer position + manual offset      (+ = I am ahead)
```

The manual offset exists for differently-cut encodes — an extra studio intro on
one copy — where the same moment sits at different timestamps.

### Three guards before acting

1. **Stale and out-of-order rejection.** A heartbeat stamped at or before the
   last one processed is dropped. Independent per-packet delay reorders messages
   routinely, and an older packet would overwrite current state with dead
   information.
2. **Post-action cooldown** of `POST_ACTION_COOLDOWN_MS` (2s) after any command
   lands. Heartbeats in flight during our own command still describe the world
   before it, and acting on them is self-inflicted oscillation.
3. **A jitter-scaled deadband**: `2 x rttStdDev`, clamped to
   `[MIN_DEADBAND_S, MAX_DEADBAND_S]` = [0.15s, 0.4s]. On a link whose RTT
   swings, the offset estimate carries that uncertainty and small drift is
   simply unmeasurable. The ceiling matters as much as the floor: unbounded, a
   link jittering by half a second buys a deadband wide enough to sit a real,
   visible desync inside and call it green forever.

Correction is also gated off entirely when: we hold authority, the film is
paused, we are waiting out a differential resume, or the tab is hidden.

### The ladder

```mermaid
flowchart TD
    hb["heartbeat → drift"] --> conv{"nudging and |drift| &lt; 0.05s?"}
    conv -- yes --> done["restore rate 1.0"]
    conv -- no --> hard{"|drift| &gt; 1.0s?"}
    hard -- no --> band{"|drift| &lt; deadband and not nudging?"}
    band -- yes --> nothing["do nothing"]
    band -- no --> nudge["rate 0.98 (ahead) or 1.02 (behind)"]
    hard -- yes --> sign{"same direction as last time?"}
    sign -- no --> reset["count = 1, nudge"]
    sign -- yes --> count{"3rd in a row?"}
    count -- no --> nudge
    count -- yes --> dir{"am I ahead?"}
    dir -- yes --> seek["seek back to min(mine, theirs)"]
    dir -- no --> catch["hold the 1.02 nudge<br/>report 'catching up', red"]
```

- **The nudge is the workhorse.** 2% is imperceptible and self-correcting; over
  ten seconds it recovers 0.2s of drift by spending time rather than position.
- **A nudge is held until it converges** (`NUDGE_CONVERGED_S`, 0.05s) rather than
  dropped the moment drift re-enters the deadband, or the rate chatters on and
  off at the band edge and never finishes the job.
- **The hard seek needs three consecutive same-direction heartbeats** — roughly
  nine seconds of agreement. Jitter cannot survive that filter. A change of sign
  resets the count.
- **A behind client never seeks forward.** `min()` is its own position, so
  "seek to catch up" would skip footage it has not watched. It holds the
  catch-up nudge and reports red instead. The next pause re-anchors it for free.
- **The 10s nudge cap is a stall check, not an escalation.** Read literally,
  "cap at 10s, escalate if unconverged" would fire on almost every drift over
  0.25s, making a visible seek the normal outcome. Instead: still closing the
  gap → keep going; not closing and under the seek threshold → stop nudging and
  let the next pause fix it.

### What the indicator shows

| Colour | Meaning |
|---|---|
| green | inside the deadband |
| amber | correcting, or waiting out a differential resume |
| red | peer disconnected, drift over a second pending confirmation, or catching up |

The authority measures drift and shows it honestly even though it never
corrects — otherwise its indicator would lie about a real desync.

## Liveness

```mermaid
stateDiagram-v2
    [*] --> OK
    OK --> Suspect: silence &gt; limit
    Suspect --> OK: any message arrives
    Suspect --> Lost: every probe unanswered
    Lost --> OK: any message arrives
    note right of Suspect
        one probe per 1s tick
        probes needed = smallest n
        with loss^n &le; 0.01,
        floored at 3, capped at 10
    end note
```

The watchdog runs every `DROPOUT_TICK_MS` (1s).

- **The limit is 8s normally, 30s when the tab is hidden or unfocused.** A
  browser throttles occluded and unfocused windows too, not only hidden ones —
  so focus counts, or the tolerant limit never applies in the case that needs it
  most: two side-by-side windows while the person looks at a third.
- **A late tick is evidence about us, not about them.** If a tick runs more than
  `TIMER_STARVED_MS` (1.5s) after its cadence, the browser was not running our
  timers — which means it was not sending our heartbeats either. The silence is
  forgiven for exactly the interval we were frozen. Without this, two windows
  starved together accuse each other on the same tick.
- **Silence is not absence.** Past the limit the engine enters a suspect phase:
  one probe per tick, declared lost only when every probe also goes unanswered.
  The number of probes is computed from measured loss — the smallest `n` with
  `p^n <= 0.01` — floored at 3 so a clean link still confirms, capped at 10 so a
  hopeless link is still called within seconds.
- **Loss is taken from the worse of the two links.** Theirs matters as much as
  ours, because their heartbeats are what we are waiting for, and they report it
  in every heartbeat.
- **After declaring it, the engine keeps talking.** One heartbeat a second, as a
  probe. Passive waiting deadlocks when both sides declare it at the same moment
  — neither has any reason to speak, and neither watchdog looks again. This is
  exactly what happens when both windows are starved together.
- **Recovery is instant and needs nothing special.** Any inbound message clears
  it.

Declaring a peer lost pauses playback: correction is the wrong tool for a lost
connection.

### Our own link, separately

A transport state change is a different thing with a different message and a
different fix: `reconnecting` while backoff runs, `self-lost` when the socket is
closed with no retry pending. The overlay offers **Try again**, which reconnects
without a reload — and therefore without losing the file.

What the numbers cost, measured against the simulator before and after the
suspect phase was added:

| loss | false alarms per 10 min, before | after | probes required |
|---|---|---|---|
| 10% | 0.3 | 0.0 | 3 |
| 30% | 3.7 | 0.1 | 4 |
| 50% | 13.9 | 0.4 | 7 |
| 70% | 31.3 | 3.3 | 10 |

Time to detect a genuinely dead peer went from ~7s to a steady ~10s at every
loss rate — the trade is deliberate. At 90% loss it is still noisy, because the
probe cap is 10; a link that bad is unusable anyway.

## Stalls and errors

A `waiting` or `stalled` event from a slow disk is treated as a dropout-lite
after `STALL_GRACE_MS` (600ms): the other side is told, so they do not walk off
without us. A media error — an unplayable codec — raises a blocking overlay
offering another file, because nothing about the session can continue without
one.

## Landing on a running session

Attaching the element marks an adopt window. If the first heartbeat arrives
while we are paused near zero (`ADOPT_FROM_S`, 2s) and the other person is
properly into the film (`ADOPT_MIN_S`, 5s), we land where they are instead of
sitting at the start. Without it, a returning player is the one everyone else
corrects toward — and if they came back holding authority, pressing play would
drag the other person back to the beginning.

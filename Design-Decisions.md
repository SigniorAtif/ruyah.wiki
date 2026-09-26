# Design Decisions

The choices that shaped everything else, the reasoning behind them, and the
places where the code deliberately departs from the specification it was written
against.

## Sync timing, not video

Streaming to the other person needs upload bandwidth most people do not have,
re-encodes something both sides already hold at better quality, and puts a
personal file on someone else's computer. If both already have the film, the
only thing genuinely missing is agreement about *when*. That single decision is
why the relay can be 350 lines with one dependency, why there is no database,
and why there are no accounts.

## Every anchor is a `min()`

Making someone rewatch ten seconds is harmless. Skipping them over ten seconds
they have not seen is not — it is footage deleted from their experience, and it
cannot be given back.

So every anchor in the system is the minimum of the two positions: the play
anchor, the hard-seek target, the differential resume. It is also why a behind
client never seeks forward to catch up, even though that is the obvious way to
close a gap: `min()` is its own position, and jumping forward would skip.

## Spend time, not position

A correction is a 2% rate nudge long before it is ever a seek. The nudge is
imperceptible, self-correcting and costs nobody a frame; a seek is visible,
destructive and often wrong by the time it lands.

This is why the hard seek needs three consecutive same-direction heartbeats —
about nine seconds of agreement — and why the 10-second nudge cap is read as a
stall check rather than an escalation. Read literally, the cap would fire on
almost every measurable drift and make a visible seek the normal outcome, which
contradicts the goal it sits under.

## When in doubt, do nothing

Three guards sit in front of the drift machinery: stale-heartbeat rejection, a
post-action cooldown, and a jitter-scaled deadband. Each exists because a wrong
correction is worse than a small drift that the next pause resolves for free.

The deadband's **ceiling** was added later and matters as much as its floor.
Unbounded, a link jittering by half a second earned itself a deadband wide
enough to hide a real, visible desync inside and report green forever. Past a
point the honest reading is not "within tolerance", it is "this link is too
noisy to measure on" — and the right response there is still to correct.

## The authority never moves

One side corrects, the other is the reference. If both corrected they would
chase each other; if neither did, nothing would converge.

Authority is pinned to a `userId` at room creation and sticky for the life of
the room, because a silent promotion would leave two clients each convinced the
other is following. The single exception — a room left with no authority present
at all — is resolved by the relay after five seconds, and **announced**.

The authority still measures drift and displays it. An indicator that lied about
a real desync because the client is not allowed to fix it would be worse than
useless.

## The relay must not understand anything

If the relay needs to read a message to forward it, the design has gone wrong.
It checks shape — size, JSON, a known type, a finite `t0` — and forwards the
**original bytes**, not a re-serialisation that would be at the mercy of key
ordering and float formatting.

The payoff is visible in the chat side channel: reactions, typing indicators,
held bursts and the frame pointer all ride on `chat` as a `kind`, and none of
them needed a relay deploy or broke an older peer.

## The relay stamps the clock

Phase 1 had the two clients ping each other, with the authority's clock as the
shared timeline. Phase 2 moved the reference to the relay, which stamps receipt
and dispatch on every ping.

It is strictly better: neither side's timeline depends on the other still being
connected, and the relay is the one party guaranteed to be present. It also
removed a whole class of confusion, because in peer mode "authority" meant both
"the one who corrects" and "the clock everyone uses", and those are not the same
job.

## Minimum delay, not median

The offset comes from the single fastest round trip in a burst. Queueing only
adds delay, and it adds it to one leg at a time — so a slow sample is one whose
legs disagreed, which is exactly the error that halving the RTT cannot absorb. A
median would average the clean sample together with the biased ones.

The reported RTT is still a median of the fastest half, because the play lead
and the deadband want a typical figure rather than a best case.

## Silence is not absence

The original liveness rule was a fixed 8-second limit against 3-second
heartbeats — a bet that two or three of them survive the link. On a lossy link
that bet loses constantly. Measured against the simulator, the old code
"detected" a peer's death at 70% loss on average **3.8 seconds before it
happened**; the alarms were pure noise.

The fix was to make silence open a *suspect phase* rather than deliver a
verdict, and to size the number of probes from **measured** loss — which the
clock bursts already provide for free, and which each side reports to the other
so both can size against the worse of the two links.

The trade is deliberate: detecting a genuinely dead peer went from ~7s to a
steady ~10s at every loss rate, instead of swinging between 1s and negative.

## A late timer is evidence about us

Two side-by-side windows, focus moves to a third application, both get
throttled, both watchdogs wake up to eight seconds of silence and accuse each
other on the same tick. The browser was not running our heartbeats either, so
the silence was ours.

Hence: forgive a tick that ran more than 1.5s late by exactly the interval it
was frozen, treat *unfocused* as throttled rather than only *hidden*, and — once
a peer has been declared lost — keep probing rather than waiting, because
passive waiting deadlocks when both sides declare it at the same moment.

## Dev tools behind a build flag, not a branch

For several releases the dev surface lived only on `dev` and every release
branch re-fought the same deletions, in the hot path, with conflicts every time.

It is now a compile-time constant: `main` and `dev` carry identical source, a
production build folds the constant to `false` and drops the code entirely, and
CI proves both halves — the markers are absent from a normal build and present
in a `RUYAH_DEV_TOOLS=1` one. Releases became a merge instead of a re-deletion.

## The file stays in memory

A `File` cannot be put in a URL, so it lives in the session store. A hard reload
of the room URL therefore has no file and sends the person back to pick one.

The consequence is that **nothing may reload the page**: a lost connection is
recovered with a button that reconnects in place, because a reload would cost
the file, and re-picking it is the thing the design most wants to avoid.

## Where the code departs from the spec

The source comments reference an original client spec and relay spec, which are
internal working documents and not published. In three places the code
deliberately does something else:

| Spec says | Code does | Why |
|---|---|---|
| §6: a fixed 500ms schedule lead | 500ms **floor**, growing with the measured link up to 1.5s | On a slower link a fixed lead delivers the command after its own `executeAt`, and the peer starts late with nothing to correct it |
| §7.4: cap the nudge at 10s, escalate if unconverged | Treat the cap as a stall check; stop nudging rather than seek under 1s of drift | Read literally it makes a visible seek the normal outcome of any drift over ~0.25s |
| §7.4: "if the correcting client is behind, it seeks forward to catch up" | Never seek forward; hold the catch-up nudge | §4's rule that every anchor is a `min()` is the tie-breaker, and it is unambiguous |

Where this wiki and the code disagree, the code is right and the wiki is a bug.

# Testing

```bash
npm test          # vitest, ~90 tests, under a second
```

Runs in CI as part of the `typecheck / lint / build` job.

## What is covered

| File | Covers |
|---|---|
| `tests/clock.test.ts` | The four-stamp estimate, the minimum-delay rule, smoothing and the converging cadence, the loss probe, which clock applies an offset |
| `tests/engine.commands.test.ts` | Scheduled play and seek, the differential resume and its cap, pause semantics, seek coalescing, anti-echo |
| `tests/engine.drift.test.ts` | Projection, the three guards, the ladder, the authority gate, sync health |
| `tests/engine.dropout.test.ts` | The suspect phase, probe counts from measured loss, starved timers, recovery, heartbeat contents |
| `tests/relay.protocol.test.ts` | Frame validation, the size cap, the type whitelist, user ids, the room-code alphabet |
| `tests/relay.rooms.test.ts` | Capacity, seat reclamation, sticky authority and promotion, the grace windows |
| `tests/readme-links.test.ts` | Every relative link in the README resolves |

No browser and no jsdom: the engine already guards every `document` and
`requestAnimationFrame` touch, because it has to survive a background tab, so a
DOM environment would hide those guards rather than exercise them.

## The harness

`tests/harness/` is three small files.

**`clock.ts`** — one knob that moves fake timers and the film together. It steps
in 5ms slices rather than one jump, because the engine finishes the last 100ms
of a scheduled command by spinning, and a slice is also what makes a 2% rate
nudge measurable.

**`fakeVideo.ts`** — a `<video>` that exists entirely on the fake clock.
`currentTime` advances at `playbackRate` while playing, and **every write to it
is recorded**:

```ts
expect(video.seeks).toHaveLength(0);        // the differential resume seeks for nothing
expect(video.seeks[0].to).toBeLessThan(video.seeks[0].from);   // a rewind, never a jump forward
```

A seek is the one correction the system is built to avoid, so the tests assert
on the list of seeks rather than on a final position — which would pass just as
happily if the engine had jumped there.

Writing `currentTime` fires `seeked`, which the engine correctly reads as a
person scrubbing. `place()` exists for arranging a starting position without
that.

**`fakeTransport.ts`** — implements the transport seam exactly, records what was
sent, and lets a test post what "arrives". `syncedNow()` is the fake clock plus
an injectable offset, so a test can run a skewed but corrected client.

## Proving the tests bite

A suite that passes against broken code is worse than no suite. Every behaviour
covered here was broken on purpose, one at a time, and the suite had to fail:

| Broken behaviour | Caught by |
|---|---|
| Offset taken from the median instead of the fastest sample | clock |
| Offset stepped instead of smoothed | clock |
| Peer-mode authority applies an offset | clock |
| Loss never recorded | clock |
| Play anchors on `max()` instead of `min()` | commands |
| Differential resume waits for nothing | commands |
| A play starts on arrival instead of at `executeAt` | commands |
| Seeks no longer coalesce | commands |
| A stale heartbeat is accepted | drift |
| The authority corrects too | drift |
| One confirmation is enough for a hard seek | drift |
| A behind client seeks instead of riding the nudge | drift |
| The deadband is unbounded | drift |
| The peer is declared lost on silence alone | dropout |
| Probe count ignores measured loss | dropout |
| A starved timer blames the peer | dropout |
| A lost peer is waited for passively | dropout |
| Unknown message types are forwarded | relay protocol |
| The size cap is gone | relay protocol |
| A ping with a bad `t0` is accepted | relay protocol |
| Room capacity is not enforced | relay rooms |
| Authority is promoted the moment it drops | relay rooms |
| An empty room is destroyed at once | relay rooms |
| A reconnect cannot reclaim its own seat | relay rooms |

24 mutations, 24 caught. Two early attempts were **not** caught, and both were
informative rather than alarming: the code carried a second, redundant guard
that absorbed the change. Those mutations were re-aimed at the branch that
actually decides the behaviour.

If you change one of these behaviours deliberately, expect the matching test to
fail. That is the test doing its job; update it in the same commit as the
change, with the reasoning in the message.

## What the suite does not cover

- **Anything visual.** Layout, animation, the chat column, the overlays.
- **The real transport.** `websocketTransport.ts` — sockets, backoff, close-code
  handling — is exercised by hand against a real relay, not by the suite.
- **Media.** Extraction, track switching and subtitle conversion need real files
  and a real decoder.
- **Two real peers.** The suite drives one engine with a scripted peer. Genuine
  two-window behaviour is still a manual check; see
  [Development](Development#the-two-window-rig).

## Writing a new test

1. Put it in `tests/`, named after the thing it covers.
2. Arrange with `place()` and `useFakeClock()`; advance with `advance(ms, [video])`.
3. Remember the heartbeat ordering guard: two heartbeats stamped at the same
   millisecond are one heartbeat. The drift helper advances the clock first for
   exactly this reason.
4. Assert on **what the engine did** — the messages it sent, the seeks it
   performed — not on internal state where a getter would let a broken
   implementation pass.
5. Break the behaviour on purpose and confirm your test fails before trusting it.

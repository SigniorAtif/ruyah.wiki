# Development

```bash
npm install
npm run dev        # the app
cd server && npm install && node index.js    # the relay
```

Then the checks that CI runs, all of which must pass before a merge:

```bash
npx next typegen && npx tsc --noEmit && npx eslint . && npm test && npm run build
```

`next typegen` comes first: Next generates the route and layout types the app's
own signatures refer to, and they do not exist in a fresh clone.

## The build flag

The dev tools — the network simulator, the mock transport, the instruments and
network panels, the sync pill, the dropout log — are **compiled out** of a
production build. They are not on a separate branch; `main` and `dev` carry the
same source.

```bash
npm run build                              # no dev tools in the bundle
RUYAH_DEV_TOOLS=1 npm run build            # with them
```

`__RUYAH_DEV_TOOLS__` is a compile-time constant defined in `next.config.ts` and
replaced by a literal at every use, so a build without it drops the code
entirely rather than hiding it. `next dev` always has them.

Use the constant **directly**, never through a re-exported variable: a value
read from a shared module is not folded, and the dev code it guards would stay
in the bundle.

Two gates keep this honest, and both run in CI on every branch:

```bash
rm -rf out && RUYAH_DEV_TOOLS=1 npm run build && node scripts/check-dev-tools.mjs present
rm -rf out && npm run build && node scripts/check-dev-tools.mjs absent
```

`absent` is the release gate. `present` exists so that a marker string which
stops appearing — because something was renamed or moved — fails loudly rather
than letting `absent` pass for the wrong reason.

## Dev mode at runtime

Separately from the build flag, a build that *has* the tools only shows them
when dev mode is on. Visit the app once with `?dev=1`; it sticks in
`localStorage` until cleared with `?dev=0`.

Dev mode also relaxes the relay address check so `ws://localhost` is accepted,
which browsers treat as a secure context.

## The two-window rig

Two **separate windows**, not two tabs. A background tab has its timers and
animation frames throttled, which silently breaks scheduled playback and makes
every measurement meaningless.

With dev mode on and the relay address left **empty**, the app uses
`MockTransport` over `BroadcastChannel`: two windows on one machine, no relay at
all, peer-mode clock. That is the fastest loop for UI work.

For anything about timing, run both windows against a real relay on localhost —
the mock has no network, so it cannot show you what latency does.

## The network simulator

With dev tools compiled in, the network panel gives the transport:

| Knob | What it does |
|---|---|
| latency | Round-trip delay, applied as half outbound and half inbound |
| jitter | Uniform ± spread on that, which causes real packet reordering |
| loss | Probability an outbound message is silently dropped |
| cable | Off means nothing leaves and nothing arrives |

The latency split matters: an outbound-only delay is a perfectly asymmetric
path, and the clock estimate cannot see asymmetry. It would hand that client an
offset wrong by half the injected latency while the drift machine read zero,
because the same bias cancels out of its own arithmetic.

The instruments panel shows drift, deadband, RTT ± σ, measured loss, playback
rate, confirmations and role live, and there are drift injectors (±0.4s, ±2.5s)
that move this client's decoder only and broadcast nothing — which is exactly
what real drift looks like.

## Useful things to try

| Question | How |
|---|---|
| Does the differential resume work? | Pause, let one side seek 1s ahead, press play. Watch for a frozen frame and **no** seek |
| Does the nudge recover drift? | Inject +0.4s and watch the rate go to 0.98 until it converges |
| Does §8 hold on a lossy link? | Set loss to 50% and leave it running. False "peer lost" should be rare |
| Does a pulled cable recover? | Turn the cable off, wait past 8s, turn it back on. Both sides should return within a beat |
| Does the seat survive a reconnect? | Pull the cable on one side for 60s. It should reclaim its seat and its role |

## Console handle

In a dev build, `__ruyah.dropoutReport()` prints the liveness ring buffer —
what the state was when a peer-lost latched, readable after the fact rather than
needing to be caught live. `__ruyah.engine` is the engine itself.

## House style

- Comments explain **why**, not what. If a constant or a branch exists because
  something failed, the comment says what failed.
- Section markers (§6.2, §7.4) point at the original specs, which are internal
  working documents. The code is the source of truth where they differ.
- Components never touch the video element. Everything goes through
  `PlayerEngine`.
- `Date.now()` belongs in `lib/sync/clock.ts` and nowhere else.
- New per-person preferences go in `localStorage`, not on the wire.

## Branches

Work goes on a branch per concern, cut from the open `release/x.y`, merged back
with `--no-ff`, and carried to `dev` by fast-forward. `main` only ever changes
through a pull request from a release branch. The first-parent line of a release
branch should be merge commits and nothing else.

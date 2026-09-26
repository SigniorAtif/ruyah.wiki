# Constants

Every tunable in the system, what it is set to, and why. Where a value is a
trade rather than a fact, the trade is spelled out.

## Clock (`lib/sync/clock.ts`)

| Constant | Value | Why this value |
|---|---|---|
| `SAMPLE_COUNT` | 7 | One sample is worthless — a single queued packet ruins it. Seven is enough for a fastest-of to be meaningful without making a burst long |
| `SAMPLE_SPACING_MS` | 120 | Spread the pings so one network hiccup cannot poison every sample in the burst |
| `BURST_TIMEOUT_MS` | 3000 | How long to wait for stragglers after the last ping. Longer than any sane RTT, short enough that a dead link is noticed |
| `RESYNC_INTERVAL_MS` | 30000 | Ordinary re-estimate cadence. Clock drift between machines is slow; this is about tracking the path, not the crystal |
| `EMPTY_BURST_RETRY_MS` | 2000 | A burst that got nothing usually means the peer is not here yet, so retry far sooner than the resync cadence |
| `DISAGREEMENT_MS` | 25 | Above this, a new estimate is a moved path rather than jitter |
| `CONVERGING_INTERVAL_MS` | 3000 | Cadence while converging. Smoothing refuses to step the offset, so a real change needs several bursts; measuring more often is the only way to converge quickly without a jump |
| `RTT_WINDOW` | 20 | Rolling window behind the jitter deadband. Includes the bad samples on purpose — the deadband wants them |
| `LOSS_WINDOW` | 5 | Bursts kept for the loss estimate. Enough to smooth, short enough to react |
| `SMOOTHING` | 0.25 | Fraction of the gap each new estimate closes. A step would teleport every scheduled `executeAt` |

## Scheduling (`lib/player/engine.ts`)

| Constant | Value | Why this value |
|---|---|---|
| `SCHEDULE_LEAD_MS` | 500 | Floor for a seek's lead. Comfortably exceeds one-way latency on any usable link |
| `PLAY_LEAD_MIN_MS` | 150 | Below this, pressing play feels like nothing happened |
| `PLAY_LEAD_MAX_MS` | 1500 | Must clear a whole relayed hop, not half of one. At the old 600ms ceiling, any slower link delivered commands after their own `executeAt` and the peer started late with nothing to correct it |
| `PLAY_LEAD_MARGIN_MS` | 80 | Headroom for scheduling noise and decoder start-up |
| `SPIN_WINDOW_MS` | 100 | Final stretch spun on rAF, because `setTimeout` drifts tens of ms under load |
| `SEEK_COALESCE_MS` | 250 | One command per burst of arrow keys. Each seek cancels the previous pending action and arms a 2s cooldown, so uncoalesced taps leave the pair fighting over dead positions |
| `SUPPRESS_MS` | 250 | Window in which our own programmatic DOM events are ignored, so an executed command is not rebroadcast as a new one |

## Differential resume (`lib/player/engine.ts`)

| Constant | Value | Why this value |
|---|---|---|
| `MAX_DIFFERENTIAL_WAIT_MS` | 2000 | Past two seconds a frozen frame reads as broken, so the ahead client seeks back to the anchor instead of waiting |
| `PEER_FRESH_MS` | 5000 | Older than this, the peer's position is a guess; the play anchors on our own position alone |
| `ADOPT_FROM_S` | 2 | Landing on a running session only happens from a standing start near zero |
| `ADOPT_MIN_S` | 5 | And only if they are properly into the film, not a second ahead of us |

## Drift (`lib/player/engine.ts`)

| Constant | Value | Why this value |
|---|---|---|
| `HEARTBEAT_INTERVAL_MS` | 3000 | Frequent enough to catch drift early, cheap enough to be invisible against a 50/s budget |
| `POST_ACTION_COOLDOWN_MS` | 2000 | Heartbeats in flight during our own command describe the world before it. Acting on them is self-inflicted oscillation |
| `MIN_DEADBAND_S` | 0.15 | Below this, drift is smaller than the measurement error |
| `MAX_DEADBAND_S` | 0.4 | Ceiling on the jitter-scaled band. Unbounded, a link jittering by half a second earns a band wide enough to hide a visible desync inside and call it green forever |
| `NUDGE_DELTA` | 0.02 | 2% — imperceptible in both directions. Large enough to recover 0.2s per ten seconds |
| `NUDGE_CONVERGED_S` | 0.05 | When a nudge is finished. Dropping it at the band edge instead makes the rate chatter |
| `NUDGE_MAX_MS` | 10000 | When a nudge is checked for progress. Read as a stall check, not an escalation |
| `NUDGE_PROGRESS` | 0.75 | A nudge that has closed a quarter of its starting gap is working; let it run |
| `HARD_DRIFT_S` | 1.0 | Above a second, a nudge alone will not recover in reasonable time |
| `HARD_DRIFT_CONFIRMATIONS` | 3 | Roughly nine seconds of agreement before a visible seek. Jitter cannot survive that filter |

## Liveness (`lib/player/engine.ts`)

| Constant | Value | Why this value |
|---|---|---|
| `DROPOUT_MS` | 8000 | Silence past this opens the suspect phase. Two to three missed heartbeats |
| `DROPOUT_TICK_MS` | 1000 | Watchdog cadence, and the baseline its own lateness is measured against |
| `TIMER_STARVED_MS` | 1500 | A tick this late means the browser stopped running our timers, so the silence is ours. Small enough that ordinary scheduling noise never trips it |
| `HIDDEN_DROPOUT_MS` | 30000 | Tolerant limit for a hidden or unfocused tab, which the browser throttles |
| `VISIBILITY_GRACE_MS` | 3000 | After returning to the foreground, let one heartbeat try to land before accusing anyone |
| `PROBE_INTERVAL_MS` | 1000 | Probe cadence while a peer is presumed lost. One small frame a second against a 50/s budget |
| `SUSPECT_FALSE_ALARM` | 0.01 | Target probability that a declared loss is wrong |
| `SUSPECT_MIN_PROBES` | 3 | Floor, so even a clean link confirms before declaring |
| `SUSPECT_MAX_PROBES` | 10 | Ceiling, so a hopeless link is still called within seconds rather than never |
| `STALL_GRACE_MS` | 600 | How long a starved decoder has to recover before it counts as a stall |

## Transport (`lib/sync/websocketTransport.ts`)

| Constant | Value | Why this value |
|---|---|---|
| `BACKOFF_MIN_MS` | 500 | First retry. Fast enough that a blip is invisible |
| `BACKOFF_MAX_MS` | 8000 | Ceiling, so a long outage does not become a long wait after it ends |
| `BACKOFF_FACTOR` | 2 | Ordinary exponential |
| `BACKOFF_JITTER` | 0.3 | Fraction drawn at random, so two clients reconnecting from the same outage never march in step |
| `CONNECT_TIMEOUT_MS` | 8000 | A socket that has not opened by now is not going to |
| Close codes | 4001–4005 | See [Wire Protocol](Wire-Protocol#close-codes) |

## Presence and config (`lib/sync/presence.ts`, `lib/relayConfig.ts`)

| Constant | Value | Why this value |
|---|---|---|
| `PROBE_TIMEOUT_MS` | 4000 | A presence probe that has not answered by now is an unreachable relay, and the lobby says so rather than guessing "empty" |
| `LAST_ROOM_TTL_MS` | 6 hours | How long a remembered room is worth offering as a rejoin. Long enough to survive an evening, short enough not to offer last week's |
| `DEFAULT_RELAY_URL` | placeholder | Deliberately not a real address in the repository. Set it, or type one into the lobby |

## Relay (`server/protocol.js`)

| Constant | Value | Why this value |
|---|---|---|
| `MAX_MESSAGE_BYTES` | 4096 | Nothing in the protocol comes close; anything that does is not our client |
| `RATE_LIMIT_PER_SEC` | 50 | Two orders of magnitude above normal traffic. It only separates "working" from "broken or hostile" |
| `RATE_WINDOW_MS` | 1000 | Fixed window, not a token bucket — see above |
| `BACKPRESSURE_BYTES` | 65536 | Past this the peer is not keeping up, and heartbeats (only) are dropped |
| `SOCKET_PING_INTERVAL_MS` | 30000 | Socket keepalive, so a dead TCP connection cannot hold a seat |
| `SOCKET_PING_MAX_MISSED` | 2 | Two missed pongs and the connection is terminated |
| `ROOM_GRACE_MS` | 90000 | An empty room outlives a total outage on both sides, which is what keeps the authority pin |
| `ROOM_CAPACITY` | 2 | Two people |
| `AUTHORITY_GRACE_MS` | 5000 | How long a room may sit with no authority present before the remaining member is promoted. Long enough for a normal 500ms-backoff reconnect to win |
| `ROOM_ALPHABET` | `ABCDEFGHJKMNPQRSTUVWXYZ23456789` | No O, 0, I, 1 or L. Codes get read aloud |
| `ROOM_CODE_LENGTH` | 6 | 31⁶ ≈ 887 million — large enough that scanning is pointless, short enough to say |
| `MAX_USER_ID_LENGTH` | 64 | It carries a display name, so allow most of one but bound it |

## Files and media (`lib/player/…`)

| Constant | Value | Why this value |
|---|---|---|
| `CHUNK_BYTES` (fingerprint) | 2 MB | Head and tail hashed, plus the exact byte size. Fast even on a 4GB file, never reads the whole thing into memory |
| `MAX_SCAN_BYTES` (probe) | 64 MB | How far into a container to look for track metadata before giving up |
| `METADATA_TIMEOUT_MS` (store) | 15000 | A file whose metadata never arrives is not going to play |
| `CAP_BYTES` (extract cache) | 1.5 GB | Ceiling on cached extracted audio before the oldest is dropped |
| `HARD_SYNC_S` (audio) | 0.25 | Beyond this an external audio track is re-seeked to the video |
| `SOFT_SYNC_S` (audio) | 0.03 | Below this, nothing is done |
| `MAX_NUDGE` (audio) | 0.05 | Ceiling on the rate nudge used to pull external audio back into line |
| `KEEP` (resume) | 40 | Films remembered at once; the least recently watched falls off |
| `KEEP` (emoji use) | 40 | Emoji tallied at once |
| `QUICK_SLOTS` | 6 | Size of the quick emoji row |
| `MAX_BURST` | 12 | Cap on a held reaction, so one key cannot spray a hundred |

## Changing one of these

Most of these values are load-bearing in a way that is not visible from the
constant itself. Before changing one:

1. Read the comment above it in the source. Most carry the failure that set
   them.
2. Check whether [the test suite](Testing) pins it. Several do — the suite is
   built to fail when a limit, a count or a cadence moves.
3. For anything in the drift or liveness tables, exercise it against the
   [network simulator](Development#the-network-simulator) at 0%, 30% and 70%
   loss before trusting it.

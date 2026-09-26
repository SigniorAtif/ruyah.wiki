# Wire Protocol

Every message is JSON, UTF-8, one frame per message, at most 4096 bytes. Every
timestamp is epoch milliseconds — no timezones, no formatted dates, anywhere.

The full union is `SyncMessage` in `lib/sync/types.ts`. The relay's whitelist is
`KNOWN_TYPES` in `server/protocol.js`; anything outside it is refused.

## Client to client, relayed verbatim

### `play`

```json
{ "type": "play", "position": 1421.5, "executeAt": 1758300000123 }
```

| Field | Meaning |
|---|---|
| `position` | The anchor: `min(sender's position, peer's projected position)` |
| `executeAt` | Shared-timeline instant to start |

`position` is a **lower bound** on where the sender will be — they wait out their
own lead if they are ahead of it. Under-reading is the safe direction: an anchor
that is too low costs a rewatch, never a skip.

### `pause`

```json
{ "type": "pause", "position": 1422.0 }
```

No `executeAt`, deliberately. See
[Playback Engine](Playback-Engine#pause). `position` is the sender's exact
position, reported so the receiver can stop projecting a peer who has stopped —
not to correct toward.

### `seek`

```json
{ "type": "seek", "position": 900, "executeAt": 1758300000500, "wasPlaying": true }
```

Authoritative for both sides. `wasPlaying` carries the resulting play state, so
one command covers "jump and keep playing" and "jump while paused".

### `heartbeat`

```json
{ "type": "heartbeat", "position": 1422.4, "playing": true, "at": 1758300000000,
  "rttMs": 63, "lossRate": 0.02 }
```

| Field | Meaning |
|---|---|
| `position`, `playing` | Where the sender is, and whether it is moving |
| `at` | When that was true, on the shared timeline |
| `rttMs` | Sender's own measured round trip (optional) |
| `lossRate` | Sender's own measured loss, 0..1 (optional) |

`at` is what makes the position usable: the receiver projects forward from it
rather than trusting a stale number. The two optional fields let each side size
its scheduling lead and its liveness probes against the **worse** of the two
links rather than only its own. A peer that omits them is simply not counted.

### `ready`

```json
{ "type": "ready", "userId": "name-9f3c2a10", "fingerprint": "8b1c…" }
```

The only identity that crosses. The wire has no display-name field, so the name
rides inside `userId` with a random suffix — which is what lets the overlay say
"waiting for their name" instead of "waiting for peer". The fingerprint is compared
locally to warn about mismatched encodes; it is never checked by the relay.

### `chat`

```json
{ "type": "chat", "userId": "…", "text": "this bit", "at": 1758300000000,
  "position": 1422.4, "id": "…", "replyTo": "…", "quote": "…",
  "kind": "text", "count": 1 }
```

Everything after `at` is optional and additive. `kind` is one of `text`,
`reaction`, `typing`, `hold`, `point`. Because the relay forwards chat verbatim
and never reads it, an entire side channel — reactions, typing indicators, held
bursts, the frame pointer — rides on this one type without a relay upgrade. An
older client shows what it understands and drops the rest. See
[Chat, Reactions and Moments](Chat-Reactions-and-Moments).

## Client to relay, terminated there

### `ping` / `pong`

```json
{ "type": "ping", "t0": 1758300000000 }
{ "type": "pong", "t0": 1758300000000, "t1": 1758300000040, "t2": 1758300000041 }
```

The relay answers and never forwards. `t1` is taken as the **first statement**
of the message handler, before parsing, rate-limit bookkeeping or anything else;
`t2` is taken as the answer is built. Everything between them is time spent on
one leg, which the client subtracts rather than splitting. See
[Clock Synchronisation](Clock-Synchronisation).

`t0` is the one field the relay validates, because it is the one field the relay
reads: a string or a `NaN` there would silently poison an offset estimate.

## Relay to client

These are not in the client-to-client union; they are connection events.

### `joined`

```json
{ "type": "joined", "userId": "…", "isAuthority": true, "roomSize": 1 }
```

Sent on accept, before any relayed frame, so the client knows its role
immediately. Sent **again** to promote the remaining member of a room whose
authority has stayed gone — a promotion is always announced, never silent.

### `peer`

```json
{ "type": "peer", "event": "joined", "userId": "…" }
{ "type": "peer", "event": "left",   "userId": "…" }
```

Room membership as connection metadata rather than a wire message, so the lobby
can show "they are here" before either side has pressed Ready.

### `presence`

```json
{ "type": "presence", "others": ["…"] }
```

The answer to a probe connection (`?probe=1`), which asks who is in a room
without taking a seat. The lobby uses it to offer a rejoin only while the other
person is still there, then the socket closes.

### `error`

```json
{ "type": "error", "code": "room_full", "message": "That room already has two people in it." }
```

Sent, then the socket closes with a matching code. The client needs the
distinction: `room_full` must not trigger reconnect backoff, and a replaced
connection must not be reported to the person at all.

## Connecting

```
wss://relay.example.com/ws?room=H48UBD&user=name-9f3c2a10
wss://relay.example.com/ws?room=H48UBD&probe=1&as=name-9f3c2a10
```

Room codes are six characters from `ABCDEFGHJKMNPQRSTUVWXYZ23456789` — no O, 0,
I, 1 or L, because codes get read aloud. A code failing that pattern is rejected
before it touches the room registry.

## Close codes

The application-private range, 4000–4999:

| Code | Name | Client behaviour |
|---|---|---|
| 4001 | `ROOM_FULL` | Fatal. No backoff; the person is told |
| 4002 | `RATE_LIMITED` | Fatal. No backoff |
| 4003 | `BAD_MESSAGE` | Fatal. No backoff |
| 4004 | `REPLACED` | Silent. Another socket took this seat; do not alarm anyone |
| 4005 | `SHUTDOWN` | Ordinary reconnect with backoff |

## Limits

| Limit | Value | Enforced at |
|---|---|---|
| Frame size | 4096 bytes | `maxPayload` on the socket, and again before parsing |
| Rate | 50 messages/second, fixed window | Per connection, before parsing |
| Room capacity | 2 | The registry |
| `userId` length | 64 characters, no control characters | Validation |

Normal traffic is well under one message per second, so the rate limit only has
to separate "working" from "broken or hostile".

## Adding a message type

1. If it can ride on `chat` as a new `kind`, do that. No relay change, and old
   clients degrade quietly.
2. If it genuinely needs a new type, it must be added to `RELAY_TYPES` in
   `server/protocol.js` **and the relay redeployed before any client sends it** —
   an unknown type is refused and the connection closed.
3. Keep it shape-only at the relay. If the relay has to understand a message to
   forward it, the design has gone wrong.

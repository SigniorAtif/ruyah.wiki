# Relay

`server/` — three files, one dependency (`ws`), no database, no disk.

It holds rooms in memory, forwards messages to the other member unmodified, and
answers ping. It does not know what a video is, never sees one, and has no
opinion about `position` or `executeAt`.

```
server/index.js      sockets, relaying, keepalive, shutdown
server/protocol.js   validation, limits, close codes
server/rooms.js      the room registry and authority
```

## The path of a frame

```mermaid
flowchart TD
    msg["frame arrives"] --> t1["t1 = Date.now()<br/>FIRST statement in the handler"]
    t1 --> refused{"connection already refused?"}
    refused -- yes --> drop1["drain in silence"]
    refused -- no --> rate{"over 50/s?"}
    rate -- yes --> close1["error rate_limited, close 4002"]
    rate -- no --> parse{"valid shape?"}
    parse -- no --> close2["error bad_message, close 4003"]
    parse -- yes --> clock{"ping or pong?"}
    clock -- ping --> pong["answer {t0, t1, t2}; never forward"]
    clock -- pong --> drop2["drop it; clients do not send these"]
    clock -- no --> peer{"peer present and open?"}
    peer -- no --> drop3["alone in the room; drop"]
    peer -- yes --> bp{"peer backed up &gt; 64KB<br/>and type is heartbeat?"}
    bp -- yes --> drop4["drop it; the next one is 3s away"]
    bp -- no --> fwd["send the ORIGINAL bytes"]
```

Two details that matter more than they look:

**`t1` is the first statement.** Not after the parse, not after the room lookup,
not after a log line. Every millisecond spent above that line is a constant bias
in the offset estimate of every client on the server.

**The forward is verbatim.** The original bytes go out, not a re-serialisation
of the parsed object, which would be at the mercy of key ordering and float
formatting. `executeAt` crosses byte-identical because nothing ever touches it.

## Rooms and seats

```mermaid
stateDiagram-v2
    [*] --> Created: first join, creator pinned as authority
    Created --> Occupied: second join
    Occupied --> Created: someone leaves
    Created --> Empty: last member leaves
    Empty --> Created: rejoin inside 90s grace
    Empty --> [*]: 90s passes, room destroyed
```

- **Capacity is two.** A third connection is refused with `room_full` (4001).
- **The same `userId` always reclaims its own seat.** A reconnect that beats the
  dead socket's close event would otherwise be refused as `room_full` by its own
  ghost — the exact case where someone's network is pulled and the old TCP
  connection hangs half-open. The old socket is then closed with `REPLACED`
  (4004), which the surviving peer never hears about.
- **A close that finds its seat already reassigned stays quiet.** Emitting
  `peer: left` there would tear down a session that is in fact live.
- **An empty room survives `ROOM_GRACE_MS` (90s).** A total outage on both sides
  would otherwise drop the authority pin, and whoever's TCP came back first
  would create a fresh room and become its authority.

## Sticky authority

The one thing here worth thinking hard about.

Authority is pinned to a `userId` at room creation and only that `userId` can
ever hold it — across disconnects, for the life of the room. If both sides
believed they were the authority, or neither did, both would stop correcting and
the whole arrangement collapses.

The exception, and why it exists:

```mermaid
sequenceDiagram
    participant A as Authority
    participant R as Relay
    participant B as Follower
    A--xR: drops
    B--xR: drops
    Note over R: room empty but alive (90s grace)
    B->>R: reconnects first
    Note over R: authority is pinned to A, who is absent
    Note over R: no authority present → 5s timer
    R->>B: joined {isAuthority: true}
    Note over B: promotion announced, never silent
```

Without it, a room can be left with two followers: nobody corrects, drift grows
without bound, and no amount of waiting fixes it because the seat is pinned to
someone who is gone. `AUTHORITY_GRACE_MS` is 5s — long enough that a normal
reconnect (500ms backoff) gets the original authority back in first.

The timer is re-checked when it fires: the authority may have reconnected, or
the room may have emptied, while it was pending. A promotion while the real
authority is present would leave two clients each convinced the other is
following.

## Validation

`parseFrame` checks shape and nothing else, in this order: size cap → JSON parse
→ object (not array, not null) → `type` is a string → `type` is known → for a
`ping`, `t0` is finite. It returns the parsed object only so the caller can
branch on `type` and read `t0`; the caller relays `raw`.

The type whitelist means a scanner probing random strings is rejected before it
reaches the room registry, and a future client's message can never be forwarded
blind to a peer that would not understand it.

`userId` must be a non-empty string, at most 64 characters, with no control
characters — those would corrupt a log line and mean nothing on the wire.

## Rate limiting and backpressure

**50 messages/second**, fixed window per connection. A fixed window rather than
a token bucket: the limit sits two orders of magnitude above normal traffic, so
the only thing it has to separate is "working" from "broken or hostile".

**Backpressure**: if the peer's socket has more than 64KB buffered, heartbeats
are dropped — a stale heartbeat is worthless, the next one is 3s away.
`play`, `pause`, `seek` and `ready` are one-shot and always queue.

## Keepalive

A socket-level ping sweep every 30s; two missed pongs and the connection is
terminated. This is a different mechanism from the client heartbeat with a
different job: without it a dead TCP connection lingers and the room stays
occupied by a ghost, which the application-level heartbeat will not clear.

## Logging

Connections are logged; message contents never are.

Room codes are the only access control in this system, so they are a credential
and do not belong in a log file. `userId` carries a display name, which is a
real person's name. Both are logged as a **six-character SHA-256 prefix** —
stable enough to follow one session through a log, useless to anyone who finds
the log.

Refused probes and malformed frames are deliberately **not** logged: anything on
the public internet gets scanned, and a log line per malformed probe is a free
way for a stranger to fill the disk.

## Environment

| Variable | Default | Notes |
|---|---|---|
| `RUYAH_PORT` | `8080` | |
| `RUYAH_HOST` | `127.0.0.1` | Loopback by default, because TLS terminates in front of it. `0.0.0.0` only for plaintext LAN testing |
| `RUYAH_PING_INTERVAL_MS` | 30000 | Test knob |
| `RUYAH_ROOM_GRACE_MS` | 90000 | Test knob |
| `RUYAH_AUTHORITY_GRACE_MS` | 5000 | Test knob |
| `RUYAH_BACKPRESSURE_BYTES` | 65536 | Test knob; set negative to force the drop branch, which loopback will never reach on its own |

The test knobs exist because a 30s keepalive and a 90s grace period are
otherwise only observable by waiting two minutes per assertion, which in
practice means nobody checks them. Production sets none of them.

## Shutdown

On `SIGINT` or `SIGTERM`: stop the ping sweep, close every socket with 4005,
clear the registry, close the server, and exit — with a 2s backstop. A clean
close means clients see a close frame and start their backoff immediately rather
than waiting out a socket timeout against a process that is already gone. A
second signal exits at once.

The upgrade path is `/ws`; anything else gets a 400 at the upgrade. See
[Running and Deploying](Running-and-Deploying) for the reverse proxy in front of
it.

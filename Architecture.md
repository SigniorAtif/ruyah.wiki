# Architecture

Two browsers, one relay, and a strict split between the part that knows about
video and the part that knows about the network.

## The pieces

```mermaid
flowchart TD
    subgraph ui["React components — never touch the video element"]
        lobby["Lobby<br/>name · room code · relay address"]
        player["VideoPlayer<br/>owns the &lt;video&gt; tag"]
        bar["ControlBar · SyncIndicator · ChatAside<br/>StageNotes · MomentMarks · FramePointer"]
    end

    subgraph state["lib/store.ts — zustand"]
        store["session state<br/>file · fingerprint · room · chat<br/>transport + engine singletons"]
    end

    subgraph engine["lib/player"]
        pe["PlayerEngine<br/>scheduling · drift · liveness"]
        media["audioTracks · subtitles · probe<br/>extractAudio · fingerprint · resume"]
    end

    subgraph sync["lib/sync"]
        tp["WebSocketTransport<br/>reconnect · backoff · presence"]
        ck["ClockSync<br/>offset · rtt · loss"]
        types["types.ts<br/>the wire union + the seam"]
    end

    video["&lt;video&gt; element"]

    lobby --> store
    bar --> store
    store --> pe
    player --> pe
    pe --> video
    pe <--> tp
    tp <--> ck
    pe --> media
    tp -. implements .-> types
```

Rules the layering enforces:

- **Components never touch the video element.** Every action — play, pause,
  seek, volume, track selection — goes through `PlayerEngine`. A local play that
  skipped the engine would never reach the other person.
- **`lib/sync` never knows what a video is.** It moves messages and measures
  time. That is what let the whole transport be swapped from a
  `BroadcastChannel` mock to a real WebSocket without the engine noticing.
- **`Date.now()` is called in exactly one file.** `lib/sync/clock.ts`. Everything
  else asks the transport for `syncedNow()`. See
  [Clock Synchronisation](Clock-Synchronisation).
- **Sync state lives in the store, never in component `useState`.** The engine
  and transport are module singletons, not store values: they are
  identity-stable objects with their own lifecycle, and they have to survive the
  client-side navigation from the lobby into the room.

## Why the file is held in memory

A `File` cannot be put in a URL. The lobby takes the file, fingerprints it, and
keeps the handle in the store; the room screen reads it from there. A hard
reload of `/room?code=…` therefore has no file and sends the person back to pick
one — deliberately, because the alternative is a dead player.

This is also why a lost connection never reloads the page: the file handle would
go with it. See the recovery path in [Playback Engine](Playback-Engine#liveness).

## A command, end to end

What happens between one person pressing space and both films moving:

```mermaid
sequenceDiagram
    participant U as Person A
    participant EA as Engine A
    participant TA as Transport A
    participant R as Relay
    participant TB as Transport B
    participant EB as Engine B

    U->>EA: play()
    Note over EA: position = min(mine, their projected position)<br/>executeAt = syncedNow() + playLead
    EA->>TA: {play, position, executeAt}
    TA->>R: JSON frame
    R->>R: validate shape only (4KB, known type, rate)
    R->>TB: the same bytes, verbatim
    TB->>EB: {play, position, executeAt}
    Note over EA,EB: both schedule against their own syncedNow()
    EA-->>EA: at executeAt (+ own lead if ahead): start
    EB-->>EB: at executeAt (+ own lead if ahead): start
```

The relay never reads `executeAt`. It cannot: it forwards the original bytes
rather than a re-serialisation, so the number crosses byte-identical.

## The lifecycle of a session

```mermaid
stateDiagram-v2
    [*] --> Lobby
    Lobby --> Room: create or join a code
    Room --> Room: pick a file, fingerprint it
    Room --> Playing: both ready
    Playing --> Playing: heartbeat every 3s
    Playing --> Suspect: silence past the limit
    Suspect --> Playing: anything arrives
    Suspect --> PeerLost: every probe unanswered
    PeerLost --> Playing: anything arrives
    Playing --> SelfLost: our own socket closed
    SelfLost --> Playing: reconnect, clock reset
    Playing --> [*]: leave
```

## Where each concern lives

| Concern | File |
|---|---|
| Session state, chat log, room code, file handle | `lib/store.ts` |
| Scheduling, drift, liveness, the video element | `lib/player/engine.ts` |
| Clock offset, RTT, loss | `lib/sync/clock.ts` |
| Socket, reconnect, backoff, authority, presence | `lib/sync/websocketTransport.ts` |
| The wire union and the transport seam | `lib/sync/types.ts` |
| Relay address, dev flag, remembered name and room | `lib/relayConfig.ts` |
| File identity | `lib/player/fingerprint.ts` |
| Audio tracks, extraction, subtitles | `lib/player/audioTracks.ts`, `extractAudio.ts`, `subtitles.ts`, `probe.ts` |
| Where each film was left | `lib/player/resume.ts` |
| Rooms, authority, grace windows | `server/rooms.js` |
| Frame validation, limits, close codes | `server/protocol.js` |
| Socket handling, relaying, keepalive | `server/index.js` |

## The transports

Three implementations of one interface (`SyncTransport` in `lib/sync/types.ts`):

| Transport | Used for | Clock reference |
|---|---|---|
| `WebSocketTransport` | Everything real | the relay (`server`) |
| `SimulatedWebSocketTransport` | A real relay through a simulated link — latency, jitter, loss, a pulled cable | the relay |
| `MockTransport` | Two windows on one machine, no relay at all, over `BroadcastChannel` | the peer |

The last two are dev tools and are compiled out of a production build. See
[Development](Development#the-build-flag).

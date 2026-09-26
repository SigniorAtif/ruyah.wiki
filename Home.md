# ruyah

**Watch the same film together, from two different places — each playing your own copy.**

Two people, one film, two separate copies of the file on two machines. ruyah
keeps the two players in step over a relay that carries a few dozen bytes every
few seconds and never sees a single frame of video.

This wiki is the full explanation: what every part does, why it does it that
way, what every constant is set to and what happens if it is set to something
else.

## Start here

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Every module, what owns what, and how a command travels end to end |
| [Clock Synchronisation](Clock-Synchronisation) | The four-stamp estimate, the minimum-delay rule, and which clock is the shared one |
| [Playback Engine](Playback-Engine) | Scheduled commands, the differential resume, the drift ladder and the liveness machine |
| [Wire Protocol](Wire-Protocol) | Every message, every field, and the rules for adding one |
| [Relay](Relay) | Rooms, sticky authority, validation, rate limiting and backpressure |
| [Constants](Constants) | Every tunable in the system, its value, and the reasoning behind it |
| [Files, Audio and Subtitles](Files-Audio-and-Subtitles) | Fingerprinting, track selection, extraction, and what stays on your machine |
| [Chat, Reactions and Moments](Chat-Reactions-and-Moments) | The side channel that rides on one message type |
| [Running and Deploying](Running-and-Deploying) | Local development, the relay, static hosting, TLS |
| [Testing](Testing) | The suite, the fake clock, and how the tests are proven to bite |
| [Development](Development) | Dev tools, the build flag, the two-window rig, the network simulator |
| [Troubleshooting](Troubleshooting) | Symptoms, causes, and what to look at |
| [Design Decisions](Design-Decisions) | The choices that shaped everything else, including the ones that were wrong |

## The idea in one diagram

```mermaid
flowchart LR
    subgraph A["Machine A"]
        af["film.mkv<br/>(local copy)"]
        av["&lt;video&gt;"]
        ae["PlayerEngine"]
        af --> av
        av <--> ae
    end

    subgraph R["Relay"]
        rr["rooms in memory<br/>2 seats · no video · no disk"]
    end

    subgraph B["Machine B"]
        be["PlayerEngine"]
        bv["&lt;video&gt;"]
        bf["film.mkv<br/>(their own copy)"]
        be <--> bv
        bv --> bf
    end

    ae <-- "play · pause · seek · heartbeat<br/>tens of bytes" --> rr
    rr <-- "the same, verbatim" --> be
```

The film never crosses the network. The only thing shared is **agreement about
when**: a position, an instant to act on it, and a heartbeat every three seconds
so each side can tell whether it has drifted.

## Why not stream it?

Streaming to the other person is the obvious approach and the wrong one for
this problem. It needs upload bandwidth most people do not have, it re-encodes
something both sides already hold at better quality, and it puts a personal file
on somebody else's computer. If you both already have the file, the only thing
genuinely missing is timing.

| | Streaming to a friend | ruyah |
|---|---|---|
| Data sent for a 2h film | tens of GB | a few hundred KB |
| Quality | re-encoded, worse | your own copy, untouched |
| Upload bandwidth needed | a lot | effectively none |
| Who holds your file | a server, or them | only you |
| Accounts | usually | none |

## The four rules everything else follows

1. **Never delete footage from someone's experience.** Every anchor position in
   the system is a `min()`, never a `max()`. Making someone rewatch ten seconds
   is harmless; skipping them over ten seconds they have not seen is not.
2. **Spend time, not position.** A correction is a rate nudge — 2% faster or
   slower — long before it is ever a seek. A seek is visible and destructive; a
   nudge is imperceptible.
3. **When in doubt, do nothing.** Every correction path is gated behind
   confirmation, a cooldown and a deadband, because a wrong correction is worse
   than a small drift that the next pause resolves for free.
4. **Only timing crosses the network.** No frames, no file names, no accounts.
   The relay cannot read a message's meaning and is not allowed to need to.

Section markers like §6.2 and §7.4 in the source comments point at the original
client and relay specifications, which are internal working documents. This wiki
is written from the code, which is the source of truth where the two differ —
see [Design Decisions](Design-Decisions#where-the-code-departs-from-the-spec).

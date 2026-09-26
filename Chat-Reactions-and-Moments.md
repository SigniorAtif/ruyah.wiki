# Chat, Reactions and Moments

Everything on this page rides on one wire type: `chat`. The relay forwards it
verbatim and never reads it, so an entire side channel exists without the relay
ever needing an upgrade.

```mermaid
flowchart LR
    subgraph one["one message type"]
        c["chat"]
    end
    c --> t["kind: text<br/>a line, optionally a reply"]
    c --> r["kind: reaction<br/>an emoji, count 1–12"]
    c --> ty["kind: typing<br/>empty text, shows the dots"]
    c --> h["kind: hold<br/>a held burst"]
    c --> p["kind: point<br/>a spot on the frame"]
```

An older client that does not know a `kind` drops what it cannot use and shows
the rest as ordinary lines. That is the whole reason for the design: adding one
of these never requires the relay, and never breaks a peer running an older
build.

## Lines

Each line carries `at` (when it was said) and `position` (the film time when the
person **started typing** it, not when they finished). A line is about the
moment it was about, so the stamp shown beside it — and the jump it performs
when clicked — points at the right frame.

Replies carry `replyTo` (the id of the line being answered) and `quote`, a short
copy of that line, so a reply still makes sense to someone who never received
the original.

Clicking a line's stamp seeks **both** players there, through the normal
scheduled seek path.

## Reactions

An emoji thrown over the frame rather than into the column. Held, it repeats: a
`hold` carries `count`, capped at `MAX_BURST` (12).

The cap is enforced on **both** ends — the picker grows toward it and the
receiver clamps to it — so a peer running a newer build with a larger limit
still cannot flood the other screen. Emoji are checked against a known set for
the same reason.

## Typing

A `typing` kind with empty text, sent at most once every 2.5 seconds while
someone is writing. It is information, not content: nothing is stored and an
older client ignores it.

## The frame pointer

Holding **P** puts a dot on both screens, labelled with the sender's name.

The spot travels as a **fraction of the picture**, not of the window. Letterbox
bars and two differently shaped windows would otherwise put "look at that" in
two different places. Releasing the key, or the window losing focus, clears it;
a lost release lapses after two seconds. It sends at most ~16 frames a second
against a 50/s budget.

## Moments

Each side keeps its own log of where reactions landed, and `lib/moments.ts` bins
them into equal stretches of the film:

```mermaid
flowchart TD
    log["reactions + chat positions<br/>(local, both sides)"] --> bins["split the film into N stretches"]
    bins --> keep["drop empty ones"]
    keep --> marks["marks on the seek bar"]
    keep --> recap["end-of-film recap"]
```

- **Marks on the seek bar** show where the two of you reacted. Clicking one
  seeks both players to the earliest thing in that stretch.
- **The recap** at the end shows each person's favourite reaction with counts,
  how often you reacted at the same time, and the busiest moments.

Nothing extra crosses the wire for either: both are computed on each side from
the same session log, which is why they agree without being synchronised.

## Held state and privacy

The chat log lives in the session store and dies with the tab. Nothing is
persisted, nothing is sent anywhere but the relay, and the relay keeps no
history — it forwards a frame to the other socket and forgets it.

The two per-person preferences here are stored locally: the six emoji you
actually use (`lib/emojiUse.ts`, tallied in `localStorage`, 40 kept) and your
sticker picks. Neither crosses the wire.

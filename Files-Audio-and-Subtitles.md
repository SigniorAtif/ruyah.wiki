# Files, Audio and Subtitles

Everything on this page happens on your own machine. The file is opened from
disk into the browser, and nothing about it — not a frame, not a name, not a
byte — crosses the network. The only exception is noted at the bottom.

## File identity

Two people can hold "the same film" in two different encodes: a different rip, a
different cut, an extra studio intro. Timestamps then do not correspond and sync
is silently meaningless — the players agree perfectly on a number that means
different moments.

So each file is fingerprinted:

```mermaid
flowchart LR
    f["film.mkv"] --> h["first 2 MB"]
    f --> t["last 2 MB"]
    f --> s["exact byte size"]
    h --> sha["SHA-256"]
    t --> sha
    s --> sha
    sha --> fp["fingerprint"]
```

Head, tail, and the exact size — the size matters, so two files sharing a head
and a tail still differ. It is fast even on a 4GB file and never reads the whole
thing into memory.

The fingerprint crosses in the `ready` message. If the two differ, the player
shows a warning that timestamps may not line up, and the **manual offset**
control becomes the right tool: it shifts measured drift by a fixed number of
seconds, so "their 100 is our 102" stops reading as a two-second desync.

## Where you left off

`lib/player/resume.ts` keeps position and duration per fingerprint in
`localStorage`, capped at 40 films, least recently watched dropped first. It is
keyed by the fingerprint rather than the filename, so the same encode is
recognised wherever it sits on disk and whatever it has been renamed to.

## Audio tracks

A film with several audio languages is common; browser support for choosing one
is not.

| Browser | Behaviour |
|---|---|
| Safari | Exposes `video.audioTracks` and switches natively. The engine just uses it |
| Chromium (Chrome, Brave, Edge) | Always plays the file's **first** audio track, with no way to choose |

So on Chromium the chosen track is extracted with ffmpeg.wasm and played from a
hidden `<audio>` element slaved to the video, whose own sound is muted.

```mermaid
flowchart TD
    v["&lt;video&gt;<br/>muted, still the only clock"] --> a["hidden &lt;audio&gt;<br/>extracted track"]
    a -- "drift &gt; 0.25s" --> hard["re-seek to the video"]
    a -- "0.03s – 0.25s" --> soft["rate nudge, capped at 5%"]
    a -- "&lt; 0.03s" --> none["leave it"]
```

The video element remains the single clock the sync engine sees; the audio is
slaved to it, never the other way round. Language choice is remembered in
`localStorage` and is **local** — like volume, each person hears their own
language, and nothing about it crosses the wire.

## Extraction

`lib/player/extractAudio.ts` runs ffmpeg.wasm.

- **The film is never copied into memory.** It is mounted read-only through
  WORKERFS and ffmpeg reads only the parts it needs straight from disk. Only the
  extracted audio lives in memory.
- Extracted tracks are cached (`extractCache.ts`) up to 1.5 GB, oldest evicted.
- Subtitles buried in an MKV are pulled out the same way and added as `<track>`
  elements; `.srt` and `.vtt` files can also be picked by hand.
- Text subtitle formats are converted to WebVTT, which is the only thing a
  browser will render.

### The one thing that leaves your machine

ffmpeg.wasm needs its core — `ffmpeg-core.js` and `ffmpeg-core.wasm` — and that
is downloaded from a public CDN (`cdn.jsdelivr.net`) the first time a track is
extracted, then cached by the browser. It is pinned to the version the wrapper
expects and is single-threaded, so no COOP/COEP headers are needed.

This is a request to a third party containing no information about your file.
If you want even that to stay local, vendor the two files and point `CORE_BASE`
at your own host. Nothing else in the system contacts anything except your
chosen relay.

## Track probing

`lib/player/probe.ts` reads the container itself to list audio and subtitle
tracks with their languages, scanning at most 64 MB before giving up. It also
decides whether the browser can play a given codec natively, which is what
chooses between "just select it" and "extract it".

## What the other person sees

Nothing from this page, except the fingerprint. Not the filename, not the track
list, not the language, not the subtitle file. Sync is timing; everything about
the file itself is yours.

# Troubleshooting

Symptoms first, since that is what you have.

## Connecting

### "That relay address will not do"

The address must be `wss://`. A browser refuses a plain `ws://` socket from an
HTTPS page and fails *silently*, so the app rejects it up front instead. In dev
mode, `ws://localhost` is allowed — browsers treat loopback as a secure context.

### The connection hangs, with nothing in the relay log

Nothing reached the relay. In order of likelihood:

1. **A firewall in front of it.** Some clouds have two — a security list in the
   provider's console and the instance's own firewall. A half-opened path
   accepts the TCP connection and then goes silent, which looks exactly like
   this.
2. **SELinux blocking the proxy** on RHEL-family systems:
   `sudo setsebool -P httpd_can_network_connect 1`. The proxy returns a gateway
   error for every upgrade while the relay sits there healthy, logging nothing.
3. **The proxy is not forwarding `/ws`.** The relay refuses any other path at
   the upgrade.

### "That room already has two people in it"

Close code 4001. The room genuinely has two seats taken. If one of them is you
on another device, close that tab — the **same** identity reclaims its seat, but
a different name is a third person.

Note that identity derives from the room code plus your display name, so two
people picking the same name in one room replace each other, and the first sees
close code 4004.

### Reconnects in a loop

`room_full`, `rate_limited` and `bad_message` are fatal and never retried;
anything else backs off 500ms → 8s with jitter. A loop therefore means the
socket is being closed by something in the middle — a proxy idle timeout shorter
than the 30s keepalive is the usual cause.

### "Could not check" on a rejoin offer

The lobby probes the relay to ask whether the other person is still in the room.
An older relay without the probe answers as `unsupported`; one that is down
answers not at all (`unreachable`). Neither means the room is empty, which is
why the lobby says which it was.

## Sync

### The two films drift apart and nothing corrects it

Check who holds authority (the instruments panel, or the sync tooltip). The
authority **never** corrects — by design — so if the follower has also stopped
correcting, look for:

- **Drift over a second with fewer than three confirmations.** The hard seek
  needs three consecutive same-direction heartbeats.
- **A behind follower.** It will never seek forward. It holds a 1.02 nudge and
  reports red until it closes the gap or the next pause re-anchors it.
- **A wide deadband.** A jittery link scales it up to 0.4s; past that it is
  capped, so this cannot hide a real desync indefinitely.
- **A hidden tab.** Correction is gated off while hidden.

### It keeps seeking, visibly

Something is defeating a guard. The usual causes are a rate left at 0.98 during
a lead calculation, a cooldown that is not being armed, or two commands racing
because a coalescing seek was not folded into a play. The instruments panel
shows confirmations and the current rate live.

### "You are watching different encodes"

The fingerprints differ: head, tail or size. Timestamps do not correspond, so
the same number means different moments. Either both use the same file, or use
the manual offset to shift one side by the difference — the offset is folded
into every drift measurement.

### Drift is reported but playback looks fine

That is the deadband doing its job — anything inside it is unmeasurable rather
than real. If the reported figure is large and the picture looks synchronised,
suspect a mismatched encode rather than the engine.

## Liveness

### "They disappeared" on a link that is working

Silence past 8s opens the suspect phase, and a lost verdict needs every probe to
go unanswered — 3 on a clean link, up to 10 on a lossy one. If this happens
anyway:

- **Check measured loss** in the instruments panel. Above 90%, the probe cap is
  reached and false alarms return; a link that bad is unusable anyway.
- **Check whether the window was in the background.** The limit becomes 30s when
  hidden or unfocused, and a starved timer is forgiven — but only if the tick
  was late by more than 1.5s.

### Both sides say the other is gone, and neither recovers

This was a real deadlock and is fixed: after declaring a peer lost, each side
keeps sending one heartbeat a second as a probe, so contact resumes from either
direction within a beat. If you see it on an old build, that is the cause.

### The overlay says the connection is lost and there is no way back

The recovery button is **Try again**, which reconnects without a reload — the
file handle would not survive a reload, and re-picking the film is the thing the
design most wants to avoid.

## Playback

### "This file will not play here"

The browser cannot decode that container or codec. Nothing is sent anywhere
either way; pick another file, or remux it locally.

### No sound, or the wrong language

Chromium always plays a file's *first* audio track. Choosing another extracts it
with ffmpeg.wasm and plays it from a hidden element slaved to the video. If that
fails, the extraction did — usually the core download. It comes from a public
CDN the first time only.

Audio language is local: each person hears their own, and it never crosses the
wire.

### Playback was blocked

The browser refused autoplay because the required gesture was skipped. Press
play again; the Ready button is normally that gesture.

### The player sends you back to pick a file

A hard reload of the room URL has no file — a `File` cannot live in a URL. This
is deliberate: the alternative is a dead player.

## Reading the diagnostics

In a dev build, `__ruyah.dropoutReport()` prints the liveness ring buffer after
the fact — what the state was when a peer-lost latched, including measured loss,
the limit in force and how many probes went unanswered.

The instruments panel shows transport state, peer presence, drift, deadband,
RTT ± σ, measured loss, rate, confirmations and role, live.

The relay logs joins, leaves, promotions, rejections and dropped-heartbeat
counts — with room codes and user ids as six-character digests. Message contents
are never logged, and refused probes are deliberately not logged at all.

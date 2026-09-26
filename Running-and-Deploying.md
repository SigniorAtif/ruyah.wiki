# Running and Deploying

Two pieces: a static frontend and a small relay. They are deployed separately
and the frontend takes its relay address at runtime, so one build works against
any relay.

Requires **Node 20+** (CI runs 22).

## Locally

```bash
git clone git@github.com:SigniorAtif/ruyah.git
cd ruyah

# 1 — the relay
cd server && npm install && node index.js      # ws://127.0.0.1:8080/ws

# 2 — the app, in a second terminal
npm install && npm run dev                     # http://localhost:3000
```

Open the app, click **Advanced**, set the relay to `ws://localhost:8080/ws`.
Create a room, send the code to the other person, both pick your copy of the
film, both press **Ready**.

Both of you need the **same encode**, not just the same film — see
[Files, Audio and Subtitles](Files-Audio-and-Subtitles#file-identity).

For a two-window rig on one machine, see [Development](Development).

## Configuration

There is no build-time configuration.

| What | Where | Default |
|---|---|---|
| Default relay shown in the UI | `lib/relayConfig.ts` → `DEFAULT_RELAY_URL` | a placeholder address |
| Relay listen port | env `RUYAH_PORT` | `8080` |
| Relay bind address | env `RUYAH_HOST` | `127.0.0.1` |

Anyone can override the relay in the UI under **Advanced**; the last value is
remembered in `localStorage`.

**Relay addresses must be `wss://`.** A browser refuses a plain `ws://` socket
from an HTTPS page and fails *silently*, which is a genuinely miserable thing to
debug — so the app rejects it up front and says why. `ws://localhost` is allowed
in dev mode, since browsers treat loopback as a secure context.

## Frontend

A static export. Any static host will do.

```bash
npm run build     # → out/
```

No server, no runtime environment, no secrets in the bundle.

## Relay

Node and one dependency (`ws`). It holds no state worth preserving — rooms live
in memory and a restart costs a 90-second room grace period — so
`Restart=always` is the whole operational story.

```ini
# /etc/systemd/system/ruyah-relay.service
[Unit]
Description=ruyah sync relay
After=network.target

[Service]
ExecStart=/usr/bin/node /opt/ruyah/server/index.js
Environment=RUYAH_HOST=127.0.0.1
Environment=RUYAH_PORT=8080
Restart=always
User=ruyah

[Install]
WantedBy=multi-user.target
```

Put TLS in front of it. Caddy needs four lines and renews certificates itself:

```
relay.example.com {
    reverse_proxy /ws localhost:8080
    reverse_proxy localhost:3000
}
```

The relay binds loopback on purpose: TLS terminates at the proxy, and binding
`0.0.0.0` would expose the relay directly, past the certificate.

```mermaid
flowchart LR
    b["browser"] -- "wss://relay.example.com/ws" --> proxy["Caddy<br/>TLS, /ws upgrade"]
    proxy -- "ws://127.0.0.1:8080/ws" --> relay["node server/index.js"]
    static["static host"] -- "the app bundle" --> b
```

## Two things that will cost you an evening

Both fail the same miserable way — the connection hangs, with no browser error
and no relay log line, because nothing ever reached the relay.

**1. Some clouds have two firewalls.** A security list in the provider's web
console, and the instance's own firewall. Open both.

```bash
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Opening only the console-side rule gives you a port that accepts a TCP
connection and then goes silent.

**2. SELinux blocks outbound proxy connections** on RHEL-family distributions.

```bash
sudo setsebool -P httpd_can_network_connect 1
```

Without it the proxy returns a gateway error for every WebSocket upgrade while
the relay sits there perfectly healthy, logging nothing.

## Sizing

A room is two sockets exchanging roughly one small frame each per three seconds,
plus a burst of seven pings every thirty. Bandwidth per room is a few hundred
bytes a second; memory is a `Map` entry and two socket buffers. The practical
limit is file descriptors, not CPU.

## Upgrading

The frontend and the relay are versioned together but deployed separately, and
the client tolerates an older relay in every case except a **new message type**.
If a release adds one, deploy the relay first — an unknown type is refused and
the connection is closed. See
[Wire Protocol](Wire-Protocol#adding-a-message-type).

A relay restart drops every socket; clients reconnect with 500ms–8s jittered
backoff, and rooms survive if the restart is inside the 90-second grace window.

## Privacy

- No accounts, no database, nothing written to disk.
- The relay logs connections, never message contents. Room codes and user
  identifiers are logged as short digests: a room code is the only access
  control in the system, and a display name is a real person's name.
- Room codes come from a CSPRNG over an alphabet with no `I`, `L`, `O`, `0` or
  `1`, and rooms hold exactly two people.
- The only third-party request the app makes is the ffmpeg core, and only if a
  track is extracted — see
  [Files, Audio and Subtitles](Files-Audio-and-Subtitles#the-one-thing-that-leaves-your-machine).

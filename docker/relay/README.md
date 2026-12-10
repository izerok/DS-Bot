# DS Bot Relay Server (self-hosted)

The Relay Server sits between the DS Bot phone app (or the browser
remote) and the computer running your bots. It forwards encrypted
frames only — it cannot read your chats. The phone and the computer
each keep an X25519 identity key; the server never sees the pairing
code, which travels inside the encrypted handshake.

Image: `ghcr.io/izerok/ds-bot-relay:latest` (built from this fork's
`main` by `.github/workflows/docker-relay.yml`; upstream ships no
relay image — the only hosted relay is the official
`wss://relay.dsbot.app`).

## Run

```sh
cd docker/relay
docker compose up -d
curl http://127.0.0.1:8787/healthz   # ok
```

- Listens on port **8787**, plain `ws://`. The link endpoint is
  `/v1/link`; the browser remote is served at `/web/`.
- Known devices persist in `./data/devices.json` (mounted at `/data`).
- Put the relay behind a TLS proxy for real use and give phones the
  `wss://` address: in the DS Bot desktop app, Settings → Phone →
  enter your server (e.g. `wss://relay.example.com/v1/link`). For
  browser remote, open `https://relay.example.com/web/` through the
  same proxy. Plain `http://`/`ws://` works on a LAN, but keys and
  secrets typed there cross the network in clear text.

## Options

All settings are environment variables; the full table is in
[`link/README.md`](../../link/README.md). The ones most people touch:

| Variable | Default | Notes |
|---|---|---|
| `PORT` | `8787` | Where the server listens |
| `DSBOT_LINK_DATA` | memory only | Set to `/data/devices.json` to persist devices |
| `DSBOT_LINK_TRUST_PROXY` | off | `1` only behind a proxy that writes `X-Forwarded-For` |
| `DSBOT_LINK_AUTH_MODE` | `off` | `off` / `optional` / `required` (cloud account JWT gate) |
| `DSBOT_LINK_DEVICE_TTL_DAYS` | none | Forget devices not seen for this many days |

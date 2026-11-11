<div align="center">

# 📞 Astra-Calls-Custom

**Custom fork of [AstraCalls](https://github.com/AstraOnlineWeb/AstraCalls) — WhatsApp voice calls straight from the browser, with fine-grained control over what gets mirrored into Chatwoot.**

[![Go](https://img.shields.io/badge/Go-1.26+-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-kelvesmoura%2Fastra--calls--custom-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/kelvesmoura/astra-calls-custom)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](#-license)

</div>

---

## What this is

This repository is a personal, production fork of **[AstraCalls](https://github.com/AstraOnlineWeb/AstraCalls)**
(by [AstraOnlineWeb](https://github.com/AstraOnlineWeb)), which is itself a fork of the
original **[WaCalls](https://github.com/JotaDev66/WaCalls)** (by [@jotadev66](https://github.com/jotadev66)).

All core functionality — native Go WhatsApp voice calls, multi-session support,
per-session Postgres, messaging API, webhooks, Chatwoot integration, in-panel call
widget — comes from the upstream project. **For how AstraCalls works, its architecture,
and the full API, see the [AstraCalls README](https://github.com/AstraOnlineWeb/AstraCalls#readme).**

This document only covers **what this fork changed**.

- 🐳 **Docker image:** [kelvesmoura/astra-calls-custom](https://hub.docker.com/r/kelvesmoura/astra-calls-custom)
- 💻 **Repository:** [KelvesMoura/Astra-Calls-Custom](https://github.com/KelvesMoura/Astra-Calls-Custom)

---

## 🔧 Improvements in this fork

Motivating scenario: use AstraCalls **only for calling** on a Chatwoot inbox that already
has another tool (e.g. **Evolution API**) handling messaging — without duplicating or
interfering with any text message.

### `mirror_device` — turn off the "sent from device" note

Upstream, any message sent directly from the phone (outside Chatwoot and outside the API)
always became a private note "📲 Sent from device" in the conversation, with no way to
turn it off. It's now configurable per session (`mirror_device: false`, which is also the
new default).

### `calls_only` — call-only inbox, zero messaging

New toggle: when `true`, it fully disables the Chatwoot messaging flow for that session
(incoming messages, groups, channels, mirror notes), leaving only the calling side active
(recording uploaded as a note, when recording is enabled). The outgoing webhook handler is
also guarded — if it's pasted into the wrong inbox by mistake, nothing gets relayed.

```json
PUT /api/sessions/{sid}/chatwoot
{
  "url": "https://your-chatwoot.com",
  "account_id": 1,
  "account_token": "...",
  "inbox_id": 6,
  "inbox_identifier": "...",
  "calls_only": true
}
```

### Fix: Dockerfile `CMD` with an obsolete flag

The upstream `Dockerfile` still shipped `-db /data/wacalls.db` in its `CMD` — a leftover
from an older SQLite-based version, incompatible with the current binary (which only
accepts `-pg-url`/Postgres). Fixed to `CMD ["-addr", ":8080", "-static", "/app/client/dist"]`.

---

## 🐳 Deploying on EasyPanel

Public image, no credentials needed: [`kelvesmoura/astra-calls-custom:latest`](https://hub.docker.com/r/kelvesmoura/astra-calls-custom).

Use the **"Docker Compose"** service type in EasyPanel — not "App via GitHub/Dockerfile".
The latter doesn't run in `network_mode: host`, and calling depends on that to detect the
real public IP and correctly publish the UDP media port. Without host networking, ICE
connects but the call drops itself a few seconds later, with no audio.

```yaml
services:
  wacalls:
    image: kelvesmoura/astra-calls-custom:v1.1.6
    command: ["-addr", ":8080", "-static", "/app/client/dist", "-debug"]
    environment:
      WACALLS_PUBLIC_IP: ${WACALLS_PUBLIC_IP}
      WACALLS_UDP_PORT: ${WACALLS_UDP_PORT}
      WACALLS_MAX_CALLS: ${WACALLS_MAX_CALLS}
      WACALLS_API_KEY: ${WACALLS_API_KEY}
      WACALLS_PG_URL: postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@127.0.0.1:5433/postgres?sslmode=disable
      WACALLS_PG_NAMESPACE: ${WACALLS_PG_NAMESPACE}
      WACALLS_PUBLIC_BASE_URL: ${WACALLS_PUBLIC_BASE_URL}
    volumes:
      - wacalls_custom_data:/app/data
    network_mode: host
    restart: unless-stopped

  postgres-wacalls:
    image: postgres:16-alpine
    command: ["postgres", "-c", "listen_addresses=127.0.0.1", "-c", "port=5433"]
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: postgres
      PGPORT: 5433
    volumes:
      - wacalls_custom_pg_data:/var/lib/postgresql/data
    network_mode: host
    restart: unless-stopped

  # wacalls/postgres run in network_mode: host, so they have no service name visible on
  # the "easypanel" network for Traefik to route the domain to — this socat proxy bridges
  # that gap.
  proxy:
    image: alpine/socat
    command: "TCP4-LISTEN:8080,fork,reuseaddr TCP4:host.docker.internal:8080"
    extra_hosts:
      - "host.docker.internal:host-gateway"
    networks:
      network_public:
        aliases:
          - <project-name>_<app-name>_proxy # e.g.: add-on_wacalls-custom_proxy
    restart: unless-stopped

networks:
  network_public:
    external: true
    name: easypanel

volumes:
  wacalls_custom_data:
    name: wacalls_custom_data
  wacalls_custom_pg_data:
    name: wacalls_custom_pg_data
```

### Wiring the domain to the proxy

In the EasyPanel dashboard, go to this app's **Domains** tab and point the domain at the
**`proxy`** service on **port `8080`** — that's the socat container, not `wacalls` directly
(since `wacalls` runs in `network_mode: host` and isn't reachable by service name on the
`easypanel` network). Traefik then routes `your-domain.com` → `proxy` (alias
`<project>_<app>_proxy` on port `8080`) → `host.docker.internal:8080` → the `wacalls`
process actually listening on the host.

**Things to watch for:**

- **The proxy alias is required and must match the project/app**: EasyPanel's Traefik
  expects an alias following the `<project>_<app>_proxy` pattern on the `easypanel`
  network. Renamed the project or the app? The alias has to follow along, or the domain
  will 404 even with everything running.
- **Give `volumes:` unique names per project** — fixed/generic volume names shared between
  two different projects on the same host make them silently share the same session and
  database.
- Postgres only listens on `127.0.0.1` — this only works because the app and the database
  share the host's network interface via `network_mode: host`.

### Integrating with Evolution API on the same inbox

Evolution API already connected and handling messages on a Chatwoot inbox, and you just
want to **add calling** to it: configure the session's `chatwoot` block with the same
`inbox_id`/`account_id` that Evolution already uses, with `calls_only: true`. Astra-Calls-Custom
will only show up on that inbox when there's an actual call.

---

## 📄 License

AGPL-3.0, inherited from AstraCalls — see [LICENSE](./LICENSE). Network use (including
SaaS) requires making the source code of your modifications available to users of the
service.

License chain: WaCalls (MIT, © jotadev66, preserved in [LICENSE.WaCalls](./LICENSE.WaCalls))
→ AstraCalls (AGPL-3.0) → Astra-Calls-Custom (AGPL-3.0, this fork).

# northlatch-gateway

The reverse proxy in front of `api.weir.social` and `portal.weir.social`.

Until 9 September 2026 this configuration existed in exactly one place: `/etc/caddy/Caddyfile` on
the droplet. No backup, no history, no record of who changed what. If that disk had failed, both
customer-facing hostnames would have had to be rebuilt from memory. This repository is that record.

## What runs where

| | |
|---|---|
| Droplet | `gateway-first`, `104.248.38.247`, fra1, `s-1vcpu-1gb` |
| Container | `xlaunch-gateway:latest`, restart `unless-stopped` |
| Bound to | `127.0.0.1:3001` — unreachable from outside the box; Caddy is the only door |
| TLS | Caddy, Let's Encrypt, automatic |

A second droplet, `services-first` at `164.92.176.156`, carries `mcp.weir.social`. It moved off
Google Cloud on 9 September 2026 when that billing account was closed. Its configuration is in
`caddy/` too once it is pulled; today only the gateway's is here.

## The two hostnames

One application answers both, on two path prefixes:

- **`/v1`, `/v1beta`, `/mcp`** — the machine surface. Agents call it with a gateway key.
- **`/api`** — the operator's own dashboard backend, behind a session.
- **`/customer-api`** — the customer surface, behind a customer's own session.

`api.weir.social` allows only the machine paths and answers `404` to everything else. It is an
allow-list rather than a deny-list, so a path added to the application later does not become public
here by default. The refusal is `404` rather than `403` because a `403` confirms the path exists.

`portal.weir.social` serves the dashboard and refuses the machine surface.

## The change made on 9 September 2026

`portal.weir.social` refused `/api/*`. The page installed there calls `/api/…` 145 times, so every
request it made about itself was answered `404` by the proxy and the page reported *"Can't reach the
server."*

`/api/*` now reaches the application on that hostname. The machine surface stays refused there.

**This does not expose anything.** Every `/api` path answers `401` without an operator session; the
authentication is the control, and hiding the path was a weaker second layer on top of it.

**The real defect is upstream and is not fixed here:** the build installed at `portal.weir.social`
is the operator's dashboard, and the customer build — the one that would call `/customer-api` — is
what belongs at that address. Until that is deployed, the operator logs into their own dashboard
there, which works.

## Restoring this

```
scp caddy/Caddyfile root@104.248.38.247:/etc/caddy/Caddyfile
ssh root@104.248.38.247 'caddy validate --config /etc/caddy/Caddyfile && systemctl reload caddy'
```

Validate before reloading, always. A Caddyfile that fails to parse takes both hostnames down.

## What is deliberately not here

No key, no token, no certificate. Caddy obtains and renews its own certificates; the container's
nine environment variables are set on the droplet and are not copied here. This repository is
private, and that is still not a reason to put a secret in it.

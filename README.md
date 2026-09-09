# northlatch-gateway

The gateway that answers `api.weir.social` and `portal.weir.social`: the application in `gateway/`,
the reverse proxy in front of it in `caddy/`, and the host's own arrangements around both.

Until 9 September 2026 the application existed on one workstation and nowhere else — no repository,
no history, no copy — while it authenticated customers and billed them for what they spent. Two bugs
in the paths that move money were found and fixed that day and could only be recorded here as loose
patch files, because there was no tree to diff them against. `gateway/` is that tree.

The proxy configuration had the same problem in smaller form: it existed only as
`/etc/caddy/Caddyfile` on the droplet, with no backup and no record of who changed what. If that disk
had failed, both customer-facing hostnames would have been rebuilt from memory.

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
- **`/customer-api`** — named in the inherited comment as the customer surface. It is not one; see
  below.

`api.weir.social` allows only the machine paths and answers `404` to everything else. It is an
allow-list rather than a deny-list, so a path added to the application later does not become public
here by default. The refusal is `404` rather than `403` because a `403` confirms the path exists.

`portal.weir.social` refuses both the machine surface and `/api`, and therefore currently serves
nothing a customer can use. See below.

## There is no customer portal yet

The comment this file inherited described three surfaces: machines on `/v1`, customers on
`/customer-api`, operators on `/api`. Only two of those exist.

`/customer-api/auth/me` returns the page shell as HTML, not data — it is the application's catch-all
answering a path it does not recognise. Inside the container there is one client build (the
operator's dashboard) and one server (`/api/*`). The customer surface is a plan written in the
present tense, and reading it as a description of the system cost most of an evening on 9 September
2026.

So `portal.weir.social` has nothing customer-facing to serve. That address is correct as configured
and empty in practice until a customer front end is built: sign-up, their keys, their usage, their
billing.

## The operator has no public door, on purpose

`/api/*` is refused on `portal.weir.social`. The dashboard is reached over an SSH tunnel and nowhere
else — `./dashboard.sh` opens one, waits until the application actually answers, opens a browser at
it, and tears it down on Ctrl-C or when the window closes. The local end binds `127.0.0.1`, so it is
not reachable from the operator's own network either.

On 9 September 2026 that refusal was briefly lifted, because the dashboard's own page could not
reach its backend and the symptom read as a proxy fault. It was restored the same evening: the page
failing there is the correct behaviour, since the operator's dashboard is not meant to work on a
public address at all.

## `api.weir.social` answers its root

A person typing the name into a browser used to get Chrome's own "page can't be found", which reads
as an outage. The root now answers `403` with one line naming what the host is for and where a human
should go instead. Every other unmatched path still answers `404`: DNS and TLS already prove the host
exists, so refusing its root reveals nothing, while refusing `/admin` with a `403` would confirm it.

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

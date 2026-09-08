# Architecture

This page goes deeper than the README's diagram: the actual containers, ports, volumes and headers as defined in `docker-compose.yml`, `caddy/Caddyfile.ideomachy` and `nginx/zz-atlas-realip.conf`.

## Containers

| Service | Image | Container name | Published port | Role |
|---|---|---|---|---|
| `postgres` | `pgvector/pgvector:pg16` | `ideomachy-pg` | `127.0.0.1:13102 → 5432` | Discourse's database |
| `redis` | `redis:7` | `ideomachy-redis` | `127.0.0.1:13103 → 6379` | Discourse cache / Sidekiq job queue |
| `app` | `discourse/discourse:latest` | `ideomachy-app` | `127.0.0.1:13100 → 80` | Discourse (nginx + unicorn + Sidekiq in one image), `mem_limit: 4g` |
| `n8n` | `n8nio/n8n:latest` | `ideomachy-n8n` | `127.0.0.1:15678 → 5678` | Automation / AI-jury workflow, `mem_limit: 2g` |

All four ports are bound to `127.0.0.1` only — nothing here is reachable from outside the host directly. Caddy, running on the host (not in compose), is the only public entry point, reverse-proxying to `127.0.0.1:13100`.

`postgres` and `redis` both define a `healthcheck`; `app` depends on both being healthy before it starts (`depends_on: condition: service_healthy`). **`app` itself has no healthcheck** — the only liveness signal in the stack is the HTTP-200 poll `scripts/ideomachy-update.sh` runs after an update, which would pass even if Sidekiq were dead and no mail were going out.

## Volumes

| Volume | Mounted at | Purpose |
|---|---|---|
| `ideomachy-pg` | Postgres data dir | Database files — the durable store |
| `ideomachy-redis` | Redis data dir | Cache/queue persistence across restarts |
| `ideomachy-shared` | `/shared` in `app` | Discourse's shared uploads/assets directory |
| `ideomachy-n8n` | `/home/node/.n8n` in `n8n` | Workflow definitions, credentials, execution history |

Plus one bind mount, read-only: `./nginx/zz-atlas-realip.conf:/etc/nginx/conf.d/zz-atlas-realip.conf:ro` into `app` — see below.

## The real-IP overlay, in full

Discourse's own in-container nginx config sets:

```nginx
proxy_set_header X-Forwarded-For $remote_addr;
```

That line **overwrites** whatever `X-Forwarded-For` the edge proxy already set, with `$remote_addr` — the address of whoever connected directly to that nginx. Behind Caddy, that is always the Docker bridge gateway (something like `10.88.22.1`), never the real visitor. Every request Discourse's Rails layer sees therefore looks like it comes from the same private IP, and Discourse keys its signup and spam rate limiting on client IP — so the entire site shares one rate-limit bucket. The symptom is the generic Discourse error *"You've performed this action too many times, please try again later"* appearing for ordinary first-time visitors, not just abusers.

`nginx/zz-atlas-realip.conf` fixes this by loading nginx's `realip` module configuration **before** Discourse's own `discourse.conf` line runs, because `/etc/nginx/conf.d/` files are read in filename order and `zz-` sorts after the base config — the fix has to win the *last write* to `$remote_addr`, not the first:

```nginx
set_real_ip_from 10.0.0.0/8;
set_real_ip_from 172.16.0.0/12;
set_real_ip_from 192.168.0.0/16;
set_real_ip_from 127.0.0.0/8;
set_real_ip_from fc00::/7;
real_ip_header X-Forwarded-For;
```

This tells nginx: when the connecting peer is inside one of these trusted private ranges (i.e., the Docker bridge, always the case here), trust its `X-Forwarded-For` header and rewrite `$remote_addr`/`$binary_remote_addr` from it instead. Because it is mounted read-only via `docker-compose.yml` rather than edited inside the running container, it survives `docker compose up -d` and image updates — editing the file inside a live container works only until the container is recreated, then silently reverts.

**A known soft spot, not yet closed:** Caddy's `reverse_proxy` directive **appends** to `X-Forwarded-For` by default rather than replacing it. Today that is safe only because nginx's `real_ip_recursive` defaults to `off`, so it reads the *last* entry in the header — which happens to be the one Caddy just wrote. Setting `header_up X-Forwarded-For {remote_host}` explicitly in `caddy/Caddyfile.ideomachy` would make that safety property hold by construction instead of by nginx default, and is worth doing before turning on `real_ip_recursive` for any reason.

## Headers set by Caddy

`caddy/Caddyfile.ideomachy` sets `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, `Referrer-Policy` and `Strict-Transport-Security` on every response. Discourse's own nginx sets overlapping headers too, so some of these currently arrive **duplicated** on the wire (harmless, but a sign the two layers aren't coordinated) — worth de-duplicating by dropping them from one side, most naturally the Caddyfile, and letting Discourse own its own security headers.

## Backup and update scripts

`scripts/ideomachy-backup.sh` calls Discourse's own `discourse backup --no-s3-uploads` inside the `app` container, copies the newest resulting `.tar.gz` out with `docker cp`, then trims container-side backups older than 7 days and host-side copies older than 30 days. Paths and the container name are all overridable via `IDEO_BACKUP_DIR`, `IDEO_LOG`, `IDEO_APP` environment variables (documented at the top of the script).

`scripts/ideomachy-update.sh` is backup-first by design: it refuses to proceed to `docker compose pull`/`up -d` unless `ideomachy-backup.sh` exits successfully first. After recreating the `app` service it polls the health URL (default `https://ideomachy.nl/`) for up to five minutes for an HTTP 200, and if `compose up -d app` itself fails, it attempts to bring the previous stack back up from the still-present image before notifying at `high` severity via an optional notify script (`IDEO_NOTIFY`).

See [[Operations]] for how these scripts are actually scheduled and run, and [[Roadmap]] for why the `app` image being pinned to `:latest` is flagged as a risk to close before tier B ships.

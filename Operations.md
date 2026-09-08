# Operations

Deploying, configuring and maintaining an Ideomachy instance.

## Deploy

```bash
git clone <this-repo> ideomachy && cd ideomachy
cp .env.example .env        # fill in every value: Discourse DB/SMTP, DISCOURSE_API_KEY, DEEPSEEK_API_KEY
docker compose up -d        # starts postgres, redis, app, n8n
```

Put `caddy/Caddyfile.ideomachy` in front (edit the hostname block and the ACME email) and reload Caddy. `docker-compose.yml` already mounts `nginx/zz-atlas-realip.conf` read-only into the `app` container — do not remove that mount; see [[Architecture]] for exactly what breaks if you do. Confirm the site answers:

```bash
curl -fsS https://<your-domain>/
```

## Running the fix scripts

Two scripts configure a live instance via the Discourse admin API. **Both default to a dry run** — they print every step and every remote call they would make without opening a connection or changing anything, until you pass `--apply`:

```bash
bash scripts/ideomachy-apply-fixes.sh              # dry run, all steps
bash scripts/ideomachy-apply-fixes.sh --apply       # execute, all steps
bash scripts/ideomachy-apply-fixes.sh --only C      # dry run of one step
bash scripts/ideomachy-apply-fixes.sh --apply --only G   # execute one step
```

`ideomachy-apply-fixes.sh` covers: trust-level and new-user posting limits, locale/site identity, Dutch category descriptions and welcome/guidelines text, Dutch Terms of Service and Privacy Policy pages, labelling the AI verdict as AI-generated, and tag-group setup. **Step G (CrowdSec allowlisting) is deliberately excluded from the default full pass** and must be run explicitly with `--apply --only G` — it depends on edge infrastructure this repo does not define. The script backs up the full site as its first step, and every setting it touches is visible and revertible under Discourse's own Settings → History.

`scripts/ideomachy-tier-a.sh` covers the beleidskaart-specific tier-A rollout: the `discourse-templates` beleidskaart template, the `jury` account and `kaartbeheerder` group, the seven critique tags (`onjuist`, `onvolledig`, `alternatief`, `waardeverschil`, `onzekerheid`, `niet-ter-zake`, `herformulering`) plus `ai-voorstel` and `onaf`, the four per-type reply-templates, and the pinned Dutch guide (`discourse/guide-hoe-werkt-een-beleidskaart.md`). Like the fixes script, it defaults to a dry run.

Read the printed dry-run output — including the Dutch text each script would post — before running either with `--apply`.

## Manual steps that stay manual

Neither script wires the AI jury workflow itself:

1. Create the `jury` (**AI-jury**) account by hand and generate its scoped API key (see [[AI-jury]] for its bio and permissions).
2. Import `n8n/workflow-beleidskaart.json` into n8n (`http://127.0.0.1:15678`) and fill in its DeepSeek and Discourse credentials — as n8n credentials, not raw env vars, once `N8N_BLOCK_ENV_ACCESS_IN_NODE` is tightened.
3. Create the Discourse webhook (`post_created`, category `arena`) pointing at the workflow's URL, and activate it.

## Backups

`scripts/ideomachy-backup.sh` runs Discourse's own `discourse backup --no-s3-uploads` inside the `app` container and copies the resulting `.tar.gz` out. **Scheduled daily at 03:10.** It keeps 30 days of backups on the host and trims container-side copies after 7 days. Paths and the container name are overridable via `IDEO_BACKUP_DIR`, `IDEO_LOG`, `IDEO_APP` — see the top of the script.

There is currently **no offsite copy** of these backups and **no restore test has been performed** — both are open items, not yet automated by anything in this repo. A backup that has never been restored should be treated as a hypothesis, not a guarantee.

## Updates

`scripts/ideomachy-update.sh` is **scheduled weekly, Monday at 04:30**. It is backup-first: it will not proceed to `docker compose pull`/`up -d` unless a fresh `ideomachy-backup.sh` run succeeds first. After recreating the `app` service it polls the health URL for an HTTP 200 for up to five minutes, and if `up -d app` itself fails, it attempts to bring the previous stack back up on the last-known image before sending a high-severity notification via the optional `IDEO_NOTIFY` script.

`docker-compose.yml` currently pins the `app` image to `discourse/discourse:latest`, so this weekly job is an **unattended, unpinned upgrade path** — a major version bump can land automatically. Pinning to a dated tag or digest closes this, and should happen before any tier-B theme component ships, since a plugin API contract change on `:latest` could break it silently mid-week.

## Real-IP pitfall

Covered in depth in [[Architecture]] and `docs/signup-spam-rate-limit-fix.md`: if the `nginx/zz-atlas-realip.conf` read-only mount is ever dropped — a manual container recreate without going through compose, say — every visitor collapses onto the Docker bridge gateway IP and Discourse's signup/spam rate limiter treats the entire site as one visitor. The symptom is the generic error *"You've performed this action too many times, please try again later"* appearing for ordinary new users. Verify the mount is present after any manual container operation, not just after `docker compose up -d`.

## Trust-level pitfall

Discourse's stock default `newuser_max_replies_per_topic` is **3** — a brand-new account cannot sustain a real multi-round debate before hitting it. Every account on a fresh instance starts at trust level 0 (TL0), and TL1 thresholds (e.g. `tl1_requires_read_posts: 30`) can be unreachable by construction on a small site with fewer than 30 readable posts. `ideomachy-apply-fixes.sh` raises `default_trust_level`, `newuser_max_replies_per_topic`, `max_replies_in_first_day` and related limits — review the exact values against your own community's size before applying; the defaults there were sized for a handful of active debaters, not a large public forum.

## CrowdSec

CrowdSec is **not part of this stack** — no bouncer directive exists in `caddy/Caddyfile.ideomachy`. If you run CrowdSec at a shared edge in front of Ideomachy (as on the reference deployment), two things need explicit handling this repo does not automate: allowlisting the app's webhook and health-check paths so the AI-jury loop and update polling are never rate-limited or banned at the edge, and giving a banned visitor a branded response rather than an opaque 403. `ideomachy-apply-fixes.sh --apply --only G` is reserved for CrowdSec steps and must be run explicitly.

## Rollback

- **Update failure:** `ideomachy-update.sh` attempts an automatic rollback to the last-known image if `compose up -d app` fails; if that also fails, restore the most recent backup via Discourse's Admin → Backups restore flow.
- **A bad configuration change** via `ideomachy-apply-fixes.sh --apply`: every setting it touches is visible and revertible in Settings → History, since the script uses the same admin API the UI does.
- **A bad tier-A rollout** via `ideomachy-tier-a.sh --apply`: the step-0 backup (or a scheduled daily backup) is the restore point; tags, templates and the `jury` account can also be deleted individually without a full restore.

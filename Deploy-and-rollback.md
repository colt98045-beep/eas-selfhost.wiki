# Deploy and rollback

All commands assume `npx wrangler login`. The kit README is the step-by-step source; this page is the checklist.

## Storage

1. Create a KV namespace for announcements and a D1 database (the README uses the name `eas-access-log`)
2. Run `scripts/configure.mjs` with your KV, D1 and account values (never commit real identifiers to a public fork if you want to keep them private)
3. Apply D1 migrations from `launcher/` (`0001` through `0004`)

All three Workers bind the same D1 database. Only the launcher binds KV.

## Cloudflare Access (admin panel)

Create a self-hosted Access application on your launcher hostname, protecting **`/admin*` and `/api/admin*` only**. Do not put `/`, `/status`, `/privacy` or the public APIs behind Access. Allow your admin email. The Worker verifies the Access JWT and fails closed if configuration is missing.

## Turnstile (US site)

Create a widget for your US hostname, put the **site key** in `us/wrangler.jsonc` (or configure.mjs), keep hostnames aligned with the Worker, and store the widget secret and a separate cookie-signing secret with `wrangler secret put`. Do not put secrets in `vars` or in git.

Also set any access-log salt you use as a Worker secret, not a plain variable.

## Deploy

Deploy each folder with `npx wrangler deploy`. For the launcher, if you use the inline shim, run `node scripts/build-inline.mjs` first, deploy that entry, then **set both cron triggers again**:

- `*/5 * * * *` — uptime samples and scheduled maintenance
- `15 9 * * *` — daily prune of visit logs, admin audit and uptime / incident history (15:09 ET)

## After deploy

- Launcher `/`, `/status`, `/api/status`, `/api/incidents` and `/privacy` return `200` when unlocked
- `/admin` without Access is `401` or `403`
- US `/` and `/api/*` return a `403` challenge; exact `/privacy` returns `200`
- Canada `/` and `/api/canada` return `200`

## Rollback

Use a previous Worker version in the Cloudflare dashboard for that script. Do not force-push git history. Re-apply launcher crons after an inline redeploy.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).


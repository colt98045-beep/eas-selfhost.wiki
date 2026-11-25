# Getting started

## Requirements

- Node.js 22 or newer (CI uses Node 24)
- Python 3.10 or newer, only for the local `eas_monitor.py` servers
- A Cloudflare account (a free plan is enough) if you want to deploy Workers, plus `npx wrangler login`

## 1. Run the tests

```bash
(cd launcher && npm test)
(cd us && node scripts/check-worker-config.mjs && for t in tests/*.test.mjs; do node "$t"; done)
(cd ca && for t in tests/*.test.mjs; do node "$t"; done)
```

All tests run offline with mocked upstreams.

## 2. Fill in your values

Placeholders include `your-subdomain.workers.dev`, `admin@example.com`, `your-github-user`, and `REPLACE_WITH_*` identifiers for your account, KV, D1 and Access app. Preview first:

```bash
node scripts/configure.mjs --dry-run --subdomain my-sub --admin-email me@mydomain.com
```

Then run it for real with the flags listed in the repository README (`--account-id`, `--kv-id`, `--d1-id`, `--access-team`, `--access-aud`, `--access-app-id`, `--turnstile-sitekey`, `--operator`, and so on). You can pass only the values you have and run it again later.

Edit the privacy policy for **your** deployment and regenerate:

```bash
(cd launcher && node scripts/sync-privacy.mjs)
```

## 3. Local dashboards only

```bash
(cd us && EAS_PORT=8080 python3 eas_monitor.py)   # http://localhost:8080
(cd ca && EAS_PORT=8081 python3 eas_monitor.py)   # http://localhost:8081
```

These proxy public feeds directly. There is no Turnstile check, no logging and no D1.

## 4. Local Workers (`wrangler dev`)

Copy each `$d/.dev.vars.example` to `.dev.vars` and use one shared `--persist-to` directory so all three Workers see the same local D1. Apply D1 migrations locally, then start the launcher, US and Canada Workers on three ports. See the repository README for the exact commands.

Local caveats:

- `/admin` fails closed without a real Cloudflare Access JWT
- The US human check needs a real Turnstile widget that includes `localhost` in its hostnames; dummy test keys are not enough, and you must not weaken the check
- Status checks and CORS still use your configured `*.your-subdomain.workers.dev` origins

Full Cloudflare deployment is in [Deploy and rollback](Deploy-and-rollback).

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).


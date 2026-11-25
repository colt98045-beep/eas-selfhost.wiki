# Overview

The self-host kit is a combined, placeholder-only copy of three Workers you can run locally or deploy to **your** Cloudflare account:

| Folder | What it is |
| --- | --- |
| `us/` | US dashboard and `/api/*` proxies (GWES + NOAA / NWS), behind Turnstile except the privacy page |
| `ca/` | Canada dashboard and `/api/canada`, `/api/active` (Environment Canada GeoMet) |
| `launcher/` | Home, public `/status`, `/privacy`, Access-locked `/admin`, uptime, incidents, announcements and lockouts |
| `schema/migrations/` | Shared D1 migrations, including incident updates |
| `scripts/configure.mjs` | Replaces placeholders with your values |

You can also run just the dashboards locally with Python (`us/eas_monitor.py` and `ca/eas_monitor.py`) and no Cloudflare services.

## Important warnings

- The privacy policy is a **template**. Rewrite `launcher/privacy/policy.html` and `policy.fr.html` for your deployment, then run `node scripts/sync-privacy.mjs`. Remove the template notice before you publish. It is not legal advice.
- Do not weaken the US Turnstile check. The only intended public HTML page without that check is exact-path `/privacy`.
- The dashboard password screen is a convenience lock, not real authentication.

Apache License 2.0. See `LICENSE` and `NOTICE`.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).


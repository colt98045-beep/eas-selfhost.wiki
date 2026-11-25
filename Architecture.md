# Architecture

Three Cloudflare Workers share one D1 database (visit logs, uptime and incidents) and the launcher alone binds a KV namespace for announcements, lockouts and extra admins.

```
Visitors ─┬─ us Worker ──── Turnstile check ─ dashboard + GWES/NOAA proxies
          ├─ ca Worker ──── dashboard + GeoMet proxies
          └─ launcher ───── / , /status , /privacy
                            /admin and /api/admin/* (Cloudflare Access)
                            crons: every 5 minutes (uptime) and 15:09 ET daily (prune)
```

## US Worker

- Entry `us/src/index.js`, assets allow-list `index.html`, `manifest.json`, `sw.js`
- Human check in front of the dashboard and APIs
- Exact `/privacy` and `/privacy/` are readable without the check
- NOAA / NWS upstream calls are cached for about 90 seconds after a request has already passed the check; GWES `/api/active` is cached for about 10 seconds
- User-Agent includes your configured repository URL

## Canada Worker

- Entry `ca/src/index.js`, assets include `privacy.html`
- `/api/canada` and `/api/active` proxy GeoMet and cache successful bodies for 90 seconds
- No Turnstile check
- Radar stays at normal map viewing, with no bulk tile fetching

## Launcher

- Public: `/`, `/status`, `/privacy`, `/api/status`, `/api/uptime`, `/api/incidents`, `/api/badge`, `/api/announcements`, `/api/maintenance`
- Access-locked: `/admin` and `/api/admin/*`
- Does not change or bypass the US human check. A US `403` challenge is treated as **Up, gated**

## D1 migrations

Apply in order: `0001_init.sql`, `0002_add_ip.sql`, `0003_uptime.sql`, `0004_incident_updates.sql`.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).


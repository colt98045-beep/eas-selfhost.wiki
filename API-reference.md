# API reference

Replace `your-subdomain` with your workers.dev subdomain.

## US Worker (`eas-repository.your-subdomain.workers.dev`)

Behind the Turnstile check unless noted. See the [US API reference](https://github.com/colt98045-beep/eas-repository/wiki/API-reference) for upstreams and cache windows.

| Path | Role |
| --- | --- |
| `/api/active` | GWES active alerts (JSON, ~10 s cache) |
| `/api/noaa` | NOAA national CAP / Atom (XML, ~90 s cache) |
| `/api/noaa/{ST}` | NOAA / NWS feed for one two-letter state |
| `/api/nws` | api.weather.gov active alerts (GeoJSON, ~90 s cache) |
| `/privacy` | Public privacy policy (no human check; exact path only) |

Unmatched `/api/*` → `404`. Non-GET/HEAD on APIs → `501`. Failed upstream with no cache → `502`.

## Canada Worker (`eas-repository-ca.your-subdomain.workers.dev`)

| Path | Role |
| --- | --- |
| `/api/canada`, `/api/active` | GeoMet weather alerts (GeoJSON, 90 s cache, `Cache-Control: public, max-age=90`) |
| `/privacy` | Bilingual privacy policy |

## Launcher (`eas-launcher.your-subdomain.workers.dev`)

| Path | Role |
| --- | --- |
| `/api/status` | Live checks of US, Canada and the launcher |
| `/api/uptime` | Uptime rollups for the status page |
| `/api/incidents` | Public incident list and timelines (no author emails) |
| `/api/badge` | shields.io endpoint (`?target=us` or `ca`, `launcher`, `overall`; optional `&metric=uptime30d`) |
| `/api/announcements` | Public announcements for one site |
| `/api/maintenance` | Public lockout / maintenance state for one site |
| `/api/admin/*` | Admin APIs; require a valid Cloudflare Access JWT |

CORS on the public launcher APIs is limited to the US, Canada and launcher origins you configure.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).


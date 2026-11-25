# Admin panel

`/admin` and `/api/admin/*` are protected by Cloudflare Access. Configure Access as described in [Deploy and rollback](Deploy-and-rollback). The Worker checks the Access JWT (issuer, audience, signature, email allow list) and fails closed.

## What operators can do

- **Announcements** — create, update and delete banners for the US, Canada and/or launcher sites
- **Lockouts** — lock or unlock a site immediately (Outage, Maintenance, Update, or Other, with an optional custom label). Switching a site to Open should save the unlock immediately
- **Scheduled windows** — schedule a future lockout; the `*/5` cron applies it
- **Incidents** — open manual incidents, post timeline updates, edit or delete your own updates
- **Visit logs and Insights** — query access logs (including IP addresses) and aggregates. The US human-check outcome is recorded when present
- **Admins** — add or remove extra admin emails in KV. The permanent admin from your configuration cannot be removed. Updating the Access policy from the panel needs an optional account API token; without it, edit the Access policy by hand

Ordinary visitors never receive the Access login cookie.

## Security notes

- Do not protect public launcher routes with Access
- Do not use the admin panel to weaken the US Turnstile check
- Collect only what you need; retention is described in [Privacy and data retention](Privacy-and-data-retention)

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).


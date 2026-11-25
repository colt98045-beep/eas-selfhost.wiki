# Incidents and status page

The launcher public status page is `/status`. It refreshes on a short interval and reads `/api/status`, `/api/uptime` and `/api/incidents`.

## Checks

The launcher probes the US site, the Canada site, and itself. A US Turnstile `403` challenge counts as **Up, gated**. The checker does not pass the US human check and does not read US API bodies. A site locked from the admin panel (or by an active scheduled window) shows as **Down** with its reason, and is listed as a **Lockout** incident. Lockout time is not counted as uptime or downtime.

Uptime is sampled every 5 minutes. The status chart shows 30 ET days. Hourly rollups are kept 35 days; closed incidents are kept 90 days after they close.

## Incident kinds

- **Health-check** — a probe was down, then recovered
- **Lockout** — an operator (or a scheduled window) locked a site. Posting Resolved on a lockout incident is rejected; it closes when the site is unlocked
- **Manual** — opened from the admin Incidents card: title, sites, severity (minor, major, critical) and type (Security incident, Outage, Degraded performance, Maintenance, Other). A manual incident **never** locks a site

Admins post updates with a status of Investigating, Identified, Monitoring or Resolved. `/status` shows the timeline newest first. Authors can edit or delete only their own updates. The public `/api/incidents` feed hides author emails.

The launcher home can show a banner of up to three active incidents, plus a count of any others, linking to `/status`.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).


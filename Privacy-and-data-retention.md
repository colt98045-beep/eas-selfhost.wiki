# Privacy and data retention

The kit's `/privacy` pages are generated from `launcher/privacy/policy.html` and `policy.fr.html` by `scripts/sync-privacy.mjs`. They are a **template** until you rewrite them for your deployment (who you are, what you collect, where it is processed, how long you keep it, your contact, and the laws that apply to you) and remove the template notice.

The template, as shipped, describes this retention, which matches the launcher prune job (`15 9 * * *`):

| Data | Automated retention |
| --- | --- |
| Visit logs (including full IP addresses) and admin audit records | 30 days, then deleted |
| Hourly uptime rollups (no visitor IPs) | 35 days, then deleted |
| Resolved incident records and their updates | 90 days after the incident closes (open incidents remain until resolved, then 90 days) |

Cloudflare Turnstile processes visitor data on the US site to perform the human check. Cloudflare Access processes administrator sign-ins. Cloudflare (Workers, D1, KV) hosts the sites. The US exact-path `/privacy` page is readable without passing Turnstile, because visit logs include challenged visitors.

You must confirm this text against **your** code, cron and hosting before you publish. The policy is not legal advice.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).


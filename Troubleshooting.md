# Troubleshooting

## Tests fail after you edit placeholders

Run `scripts/configure.mjs` consistently, then re-run each suite from `launcher/`, `us/` and `ca/`. US tests include a config guard that fails if the Turnstile gate, API routes or asset allow-list would be dropped.

## `/admin` is always 403

The admin panel fails closed without a valid Cloudflare Access JWT. Local `wrangler dev` will not pass it unless you point Access at a real application and send a real token. Deploy the launcher and use the Access login, or develop the UI against the deployed Worker.

## You cannot pass the US human check locally

Cloudflare's dummy Turnstile keys are not enough. Create a real widget whose hostnames include `localhost`, set the site key and secret, and add `localhost` to the hostname list for local runs only. Do not weaken the check.

## Launcher status still talks to `*.your-subdomain.workers.dev`

That is expected until you run `configure.mjs` with your subdomain (or edit the origins). Local dashboards will not see announcements if the launcher URL is unreachable; they simply show nothing.

## Crons did not prune logs or record uptime

After an inline launcher deploy, set both cron triggers again: `*/5 * * * *` and `15 9 * * *`.

## D1 errors or missing incident timelines

Apply migrations `0001` through `0004` to the remote database.

## US APIs return a challenge page after deploy

Expected without a successful human check. Confirm exact `/privacy` is `200` and that `/` and `/api/*` are `403` challenges — that means the gate is still in place.

---
Documentation for the EAS project. Licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Dates are DD/MM/YYYY; times are 24-hour America/New_York (ET).


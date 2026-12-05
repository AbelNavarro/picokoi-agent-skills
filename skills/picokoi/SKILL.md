---
name: picokoi
description: >-
  Monitor cron jobs, CI pipelines, backups, and other scheduled tasks with
  Picokoi heartbeat checks. Use when the user asks to monitor a scheduled job,
  set up dead-man's-switch / cron alerts, check why a job is down or missed a
  run, wire up a Picokoi ping URL, or verify that a job is reporting in — even
  if the user does not have a Picokoi account yet.
---

# Picokoi Monitoring Skill

Picokoi monitors scheduled jobs by **heartbeat**: after a job succeeds, it sends an HTTP request to its unique ping URL (`https://ping.picokoi.com/pk_...`). If a ping is late or the job calls `<ping_url>/fail`, Picokoi alerts the user's integrations (Slack, Discord, Microsoft Teams, Telegram, or a signed webhook). If Picokoi itself is degraded, affected checks report `UNKNOWN` instead of false `DOWN` alerts.

## Guardrails

- **Heartbeat monitoring only:** Picokoi does not run user jobs and does not actively probe public website URLs. It tracks scheduled tasks that call their ping URL.
- **Interval or 5-field UTC cron schedules:** Every check uses `grace_sec` (60 to 604,800 s) plus either `period_sec` (60 to 31,536,000 s) or a standard 5-field UTC `cron_expr` (e.g. `"0 3 * * *"` for daily at 03:00 UTC, `"23 * * * *"` for minute 23 of every hour UTC).
- **Ask before modifying code:** Scan the repository read-only first, propose the exact checks and code/crontab edits, and get the user's confirmation before editing files or creating checks.
- **Never fake verification:** A check is only proven once the **actual job** runs and pings Picokoi. Never call `curl "$PING_URL"` yourself just to flip a check to `UP` and report it verified.
- **Never commit secrets:** Treat ping URLs (`pk_...`), API tokens (`pko_...`), trial tokens (`pkt_...`), and claim URLs (`https://picokoi.com/claim#pkt_...`) as secrets. Store ping URLs in environment variables or CI secrets (e.g. `PICOKOI_PING_URL`), never hardcoded in committed source files.

## Choose Your Connection Path

Check what is available in order:

1. **Picokoi MCP tools are connected** (`list_checks`, `create_check`, `verify_check_ping`, etc.) → use **Path 1 (MCP)**.
2. **User already has `PICOKOI_API_TOKEN`** (`pko_...`) in the environment → use **Path 2 (REST API with account)**.
3. **No MCP connection and no account/token yet** (and you have shell access) → use **Path 3 (No-account trial + claim link)**. Zero signup friction; the user claims the working check afterwards with Google sign-in and keeps the exact same ping URL.
4. **No MCP connection and no shell** → guide the user to connect the remote MCP server (`https://picokoi.com/mcp`) or sign in at `https://picokoi.com`.

---

## Workflow A: Set Up Monitoring for a Scheduled Job

### Step 1 — Discover jobs (read-only)
Inspect the repository or system configuration for scheduled tasks:
- `crontab`, `/etc/cron.*`, systemd `.timer` / `.service` units
- `.github/workflows/*.yml` with `on: schedule:`
- Kubernetes `CronJob` manifests, `docker-compose.yml` worker loops, Celery Beat / cron wrappers, backup scripts

Summarize each job's name, cadence, failure behavior, and proposed `period_sec` and `grace_sec`. Ask the user to approve before creating checks or editing files.

### Step 2 — Create the check

#### Path 1: Connected MCP tools
Call `create_check` with `name`, `period_seconds`, and `grace_seconds`.
- The response returns `ping_url`, `curl`, and `fail_url`.
- If the user asks about alerts, call `list_integrations` to confirm at least one integration exists (otherwise direct them to `https://picokoi.com/app/alerts`).

#### Path 2: REST API with `PICOKOI_API_TOKEN`
1. Find the default project ID via `GET https://picokoi.com/v1/projects`.
2. Create the check via `POST https://picokoi.com/v1/projects/{project_id}/checks`.
See [references/api-and-mcp.md](./references/api-and-mcp.md) for exact payloads.

#### Path 3: No-account trial (one `curl`, no auth)
```bash
curl -sS https://picokoi.com/v1/trial/checks -d '{"name":"nightly-backup","cron":"0 3 * * *"}'
```
Use `"every":"15m"` (or `"1h"`, `"7d"`) for interval jobs, and an optional `"grace":"10m"`. The canonical `{"name":…,"schedule":{…}}` body also works.
**Several jobs?** Create the first check as above, then send the `trial_token` it returned as `-H "Authorization: Bearer pkt_YOUR_TRIAL_TOKEN"` when creating each further check: they join the same trial (up to 10), and the user claims them all with **one** `claim_url`.
Save from the JSON response:
- `ping_url` and `curl` (to wire into the job via env var / secret)
- `trial_token` (`pkt_...`, to check verification status)
- `claim_url` (`https://picokoi.com/claim#pkt_...`, to hand to the user)
- `expires_at` (24 h if never pinged; extends to 72 h from creation once verified)

### Step 3 — Instrument the job
Add the ping so it runs **only after the job succeeds**, and optionally calls `<ping_url>/fail` on failure:
```sh
<job-command> && curl -fsS -m 10 --retry 5 --retry-connrefused "$PICOKOI_PING_URL"
```
Consult [references/job-recipes.md](./references/job-recipes.md) for crontab, systemd, GitHub Actions, Docker, Python, and Node patterns.

### Step 4 — Verify with a real run
Record the current UTC timestamp (RFC 3339), then run the instrumented job once (or ask the user to trigger it).
- **Path 1 (MCP):** Call `verify_check_ping(check_id, since)` and confirm `received: true` and `state: "UP"`.
- **Path 2 (REST):** Poll `GET https://picokoi.com/v1/checks/{id}` and confirm `state` is `"UP"` and `last_ping_at` is at or after the run time.
- **Path 3 (Trial):** Poll until `"verified": true` (for several checks, `GET /v1/trial/checks` lists them all):
  ```bash
  curl -sS https://picokoi.com/v1/trial/check \
    -H "Authorization: Bearer pkt_YOUR_TRIAL_TOKEN"
  ```
  Replace `pkt_YOUR_TRIAL_TOKEN` with the `trial_token` from the create response.

### Step 5 — Hand off cleanly
- If using **Path 3 (Trial)**, give the user the `claim_url` and explain:
  1. Treat the claim link like a private invitation (first person to open and confirm claims it).
  2. Signing in with Google at `claim_url` moves the check (or every check of the trial) into their account **with the exact same ping URL** — nothing in the job needs to change. Integrations they already have start alerting at once.
  3. **Trial checks send no alerts** until claimed and an integration (Slack, Discord, Teams, Telegram, or webhook) is added at `https://picokoi.com/app/alerts`.
  4. Unclaimed checks expire automatically (`expires_at`).

---

## Workflow B: Diagnose a Check or Outage

1. Call `list_checks` (or filter by `state: "DOWN"` / `"UNKNOWN"`).
2. Call `get_check(check_id)` to inspect recent pings and state transitions.
3. Interpret the state accurately:
   - **`NEW`**: Never pinged yet. Alerts are inactive until the first real ping arrives.
   - **`UP`**: Healthy; last ping arrived within `period_sec`.
   - **`LATE`**: Expected time passed, still inside `grace_sec`. Not alerting yet.
   - **`DOWN`**: Missed deadline (`period_sec + grace_sec`) or received a `/fail` ping. Report when it went down, when it last pinged, and the transition reason.
   - **`UNKNOWN`**: A Picokoi service outage overlapped the check's expected arrival window; alerts were suppressed to prevent a false alarm. Point the user to `https://picokoi.com/status` — do **not** blame the user's job.
   - **`PAUSED`**: Pings are still recorded, but deadlines and alerts are suspended.
4. If the user asks for ping source IP addresses, explain that Picokoi intentionally omits source IPs and user agents from assistant responses for privacy; offer ping timestamps and state history instead.

## Additional References

- Exact REST endpoints, schemas, and all 13 MCP tools: [references/api-and-mcp.md](./references/api-and-mcp.md)
- Job instrumentation recipes (cron, systemd, GitHub Actions, shell, Python, Node): [references/job-recipes.md](./references/job-recipes.md)
- Live service docs: `https://picokoi.com/help` and `https://picokoi.com/llms.txt`

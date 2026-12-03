# Picokoi API and MCP Reference

- **Web & REST API:** `https://picokoi.com`
- **Remote MCP (Streamable HTTP):** `https://picokoi.com/mcp`
- **Ping ingress:** `https://ping.picokoi.com/<ping_token>` (append `/fail` for immediate failure)
- **Status page:** `https://picokoi.com/status`

## 1. MCP Tools (13 tools)

Connect to `https://picokoi.com/mcp` using OAuth 2.1 (interactive clients) or `Authorization: Bearer pko_...` (headless/CI).

| Tool | Kind | Purpose |
|---|---|---|
| `get_account` | Read | Connected email, `checks_used`, `checks_allowed`, and web URL. |
| `list_checks` | Read | List checks (optional `state`: `NEW`, `UP`, `DOWN`, `PAUSED`, `UNKNOWN`). |
| `get_check` | Read | One check with its 5 most recent pings and state transitions (no IPs). |
| `create_check` | Write | Create a heartbeat check (`name`, `period_seconds` or `cron_expr`, `grace_seconds`, optional `integration_ids`). Returns `ping_url`, `curl`, `fail_url`. |
| `update_check` | Write | Rename a check or change `period_seconds`, `cron_expr`, or `grace_seconds`. |
| `pause_check` | Write | Suspend deadline evaluation and alerts until resumed. |
| `resume_check` | Write | Resume a paused check. |
| `delete_check` | Destructive | Permanently delete a check and its history; its ping URL stops working. |
| `get_ping_url` | Read | Retrieve a check's secret `ping_url`, `curl` line, and `fail_url`. |
| `rotate_ping_url` | Destructive | Replace the ping token (old URL stops working within 30 s). |
| `verify_check_ping` | Read | Check whether a real ping arrived at or after `since` (RFC 3339). |
| `list_integrations` | Read | List alert destinations (Slack, Discord, Teams, Telegram, webhook) with masked targets. |
| `send_test_notification` | Write | Queue a test alert to one integration (max 5/hour per integration). |

## 2. No-Account Trial REST API

No authentication required to create. Supports interval (`period_sec` 60–31,536,000) or 5-field UTC cron (`cron_expr`, `timezone: "UTC"`) schedules, with `grace_sec` 60–604,800. Answers are indented JSON without `null` fields; add `?format=text` (or `Accept: text/plain`) for a short plain-text card.

### Create a trial check
The body is optional (empty → a daily check named `trial-check`). Short form:
```http
POST https://picokoi.com/v1/trial/checks

{"name": "nightly-backup", "cron": "0 3 * * *", "grace": "1h"}
```
or `{"name": "queue-worker", "every": "15m"}` (durations: `90s`, `15m`, `1h`, `7d`, or seconds; grace defaults to 1 h, or a quarter of a period under 1 h). The canonical form also works:
```json
{"name": "nightly-backup", "schedule": {"kind": "interval", "period_sec": 86400, "grace_sec": 3600}}
```
Sending `schedule` together with `every`/`cron`/`grace` is `400 invalid_schedule`.

Returns `201 Created`:
- `ping_url`, `curl` — **shown only once**, in this response.
- `trial_token` (`pkt_...`) and `bundle_count` (checks sharing this token).
- `status_url`: `https://picokoi.com/v1/trial/check`; `checks_url`: `https://picokoi.com/v1/trial/checks`
- `claim_url`: `https://picokoi.com/claim#pkt_...` (token in fragment so it stays out of server logs)
- `verified`: `false` initially
- `expires_at`: 24 h from creation; moves to 72 h from creation after the first real ping.
- Rate limits: 20/hour and 60/day per client address, 30/min globally (`429` with `Retry-After`), or `503 trials_full`.

### Several jobs: one claim link (bundle)
Send the first check's token when creating more checks:
```http
POST https://picokoi.com/v1/trial/checks
Authorization: Bearer pkt_...

{"name": "hourly-sync", "every": "1h"}
```
The new check joins the same trial (up to 10 live checks: `409 bundle_full` beyond that) and the same `claim_url` claims them all, all or nothing. A token whose checks were all claimed or expired returns `404`: create without `Authorization` to start over.

```http
GET https://picokoi.com/v1/trial/checks
Authorization: Bearer pkt_...
```
Returns `{"count": N, "claim_url": "...", "checks": [...]}`, oldest first, without ping URLs. `404` once claimed or expired.

### Check trial verification status
```http
GET https://picokoi.com/v1/trial/check
Authorization: Bearer pkt_...
```
Returns `200 OK` for the newest check of the trial, with `state`, `display_state`, `verified`, `verified_at`, `last_ping_at`, `expires_at`, `bundle_count`, and `claim_url` (never repeats `ping_url`). Returns `404` once claimed or expired.

## 3. Authenticated REST API (`/v1`)

Requires an API token (`pko_...`) created at `https://picokoi.com/app/settings#tokens`, sent as `Authorization: Bearer pko_...`.

| Method & Path | Scope | Purpose |
|---|---|---|
| `GET /v1/me` | `account:read` | Current account info and check counts |
| `GET /v1/projects` | `account:read` | List projects (find `project_id`) |
| `GET /v1/projects/{pid}/checks` | `checks:read` | List checks (supports `?state=...&limit=100`) |
| `POST /v1/projects/{pid}/checks` | `checks:write` | Create a check (same JSON body as trial create) |
| `GET /v1/checks/{id}` | `checks:read` | Get check details |
| `PATCH /v1/checks/{id}` | `checks:write` | Update check name or schedule |
| `DELETE /v1/checks/{id}` | `checks:write` | Delete check |
| `POST /v1/checks/{id}/pause` | `checks:write` | Pause check |
| `POST /v1/checks/{id}/resume` | `checks:write` | Resume check |
| `POST /v1/checks/{id}/rotate-token` | `checks:write` | Rotate ping URL |
| `GET /v1/checks/{id}/pings` | `checks:read` | Recent ping events |
| `GET /v1/checks/{id}/transitions` | `checks:read` | Recent state transitions |
| `GET /v1/projects/{pid}/channels` | `channels:read` | List alert integrations |
| `POST /v1/channels/{id}/test` | `channels:write` | Send a test notification |
| `GET /v1/status/outages` | Public | Recorded Picokoi outage windows |

## 4. Ping Endpoints

- **Success:** `GET`, `POST`, or `HEAD` to `https://ping.picokoi.com/pk_...`
- **Explicit failure:** `GET`, `POST`, or `HEAD` to `https://ping.picokoi.com/pk_.../fail`
- Recommended `curl` flags: `curl -fsS -m 10 --retry 5 --retry-connrefused "$PICOKOI_PING_URL"`

# Picokoi API and MCP Reference

- **Web & REST API:** `https://picokoi.com`
- **Remote MCP (Streamable HTTP):** `https://picokoi.com/mcp`
- **Ping ingress:** `https://ping.picokoi.com/<ping_token>` (append `/fail` for immediate failure)
- **Event ingress:** `https://ping.picokoi.com/e/<event_token>` (`pke_...`; `POST` or `GET`)
- **Status page:** `https://picokoi.com/status`

## 1. MCP Tools (21 tools)

Connect to `https://picokoi.com/mcp` using OAuth 2.1 (interactive clients) or `Authorization: Bearer pko_...` (headless/CI).

| Tool | Kind | Purpose |
|---|---|---|
| `get_account` | Read | Connected email, `checks_used`, `checks_allowed`, `event_sources_used`, `event_sources_allowed`, and web URL. |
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
| `list_integrations` | Read | List alert destinations (Slack, Discord, Teams, Telegram, email, webhook) with masked targets. |
| `send_test_notification` | Write | Queue a test alert to one integration (max 5/hour per integration). |
| `send_event` | Write (open world) | Notify now: `title`, optional `message`, `level`, `url`, `tags`, `data`, `dedup_key`; optional `event_source_id` **or** `integration_ids` (neither = every enabled integration). Returns `event_id`, `delivery_count`, `deduplicated`, `web_url`. |
| `list_event_sources` | Read | Event sources with `status`, `event_count_total`, `last_event_at`, `integration_count`, `web_url` (never the event URL). |
| `get_event_source` | Read | One event source and its 5 most recent events with delivery counts. Producer text only with `include_payload: true`, wrapped in `untrusted_event_data` (≤ 1 KiB); never source IPs. |
| `create_event_source` | Write | Create an event source (`name`, optional `integration_ids`). Returns the secret `event_url`, `curl` (JSON) and `curl_text` (plain text). |
| `update_event_source` | Destructive | Rename, relink `integration_ids`, or pause/resume (`paused: true/false`). |
| `delete_event_source` | Destructive | Permanently delete an event source and its history; its event URL stops working. |
| `get_event_url` | Read | An event source's secret `event_url` and `curl` examples (needs `events:write`). |
| `rotate_event_url` | Destructive | Replace the event URL (old URL stops working within 30 s). |

Event tools need the `events:read` / `events:write` scopes. Connections and tokens created before events existed don't have them: reconnect the connector, or create a token with the **Read & write** or **Events only** preset.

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

### Trial event sources (same bundle)
```http
POST https://picokoi.com/v1/trial/event-sources
Authorization: Bearer pkt_...        (optional: join an existing bundle)

{"name": "signups"}
```
Body optional (`{}` → `trial-events`). Returns `201` with `event_source`, `event_url` and `curl`/`curl_text` (**shown only here**), `trial_token`, `bundle_count`, `status_url`, `bundle_url`, `claim_url`, `expires_at`, `alerts`, `next_steps`. `?format=text` works too. Checks and event sources share the 10-item bundle and the trial rate limits.

- `GET https://picokoi.com/v1/trial/event-sources` (`Authorization: Bearer pkt_...`): the bundle's event sources with `verified`, `event_count_total`, `last_event_at` and up to 5 `recent_events` (title, level, time; no IPs, no event URL).
- `GET https://picokoi.com/v1/trial/bundle`: `{"count", "claim_url", "alerts", "checks": [...], "event_sources": [...]}`.
- Events sent to a trial source are stored with `suppressed_reason: "trial"` and notify no one. Claiming moves every check and event source to the user's account with the same URLs and links their integrations.

## 3. Authenticated REST API (`/v1`)

Requires an API token (`pko_...`) created at `https://picokoi.com/app/settings#tokens`, sent as `Authorization: Bearer pko_...`.

| Method & Path | Scope | Purpose |
|---|---|---|
| `GET /v1/me` | `account:read` | Current account info, check and event source counts and limits |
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
| `GET /v1/projects/{pid}/event-sources` | `events:read` | List event sources (no event URLs) |
| `POST /v1/projects/{pid}/event-sources` | `events:write` | Create an event source (`{"name", "channel_ids"?}`); returns `event_url`, `curl`, `curl_text` |
| `GET /v1/event-sources/{id}` | `events:read` | One event source (`event_url` only with `events:write`) |
| `PATCH /v1/event-sources/{id}` | `events:write` | Update `name`, `channel_ids`, `paused` |
| `DELETE /v1/event-sources/{id}` | `events:write` | Delete an event source |
| `POST /v1/event-sources/{id}/pause` · `/resume` · `/rotate-token` | `events:write` | Pause, resume, new event URL |
| `GET /v1/event-sources/{id}/events` | `events:read` | The source's recent events with `delivery_summary` |
| `POST /v1/projects/{pid}/events` | `events:write` | Send an event now (every channel, `channel_ids`, or `event_source_id`; not both). `202`, or `200` with `deduplicated: true` |
| `GET /v1/projects/{pid}/events` | `events:read` | Recent events (`?event_source_id=`, `?direct=true`, `?since=`, `?limit=`, `?cursor=`) |
| `GET /v1/events/{id}` | `events:read` | One event with per-integration `deliveries` (status, attempts, last error) |
| `GET /v1/status/outages` | Public | Recorded Picokoi outage windows |

Full machine-readable spec: `https://picokoi.com/openapi.json`.

## 4. Ping Endpoints

- **Success:** `GET`, `POST`, or `HEAD` to `https://ping.picokoi.com/pk_...`
- **Explicit failure:** `GET`, `POST`, or `HEAD` to `https://ping.picokoi.com/pk_.../fail`
- Recommended `curl` flags: `curl -fsS -m 10 --retry 5 --retry-connrefused "$PICOKOI_PING_URL"`

## 5. Event Endpoints (`https://ping.picokoi.com/e/pke_...`)

- `POST` (JSON or plain text, ≤ 16 KiB) or `GET` (query parameters only). JSON for `application/json`, any `*/*+json` type, or an object-shaped body sent by `curl -d` without a type; otherwise the body is the message (cut at 4 KiB).
- Fields: `title` (≤ 200; defaults to the source name), `message` (≤ 4,000), `level` (`info` default, `success`, `warning`, `error`), `url` (`http(s)` only, never fetched), `tags` (≤ 10), `data` (JSON object ≤ 4 KiB, depth ≤ 4), `dedup_key`.
- Query parameters `title`, `message`, `level`, `url`, `tags` (comma-separated), `dedup_key`, and the `X-Picokoi-Title` header work in every mode (JSON fields win).
- Unknown top-level JSON keys are collected into `data` (third-party webhook pass-through); with `data` also set they answer `400`.
- Retry key: `Idempotency-Key` (or `X-Picokoi-Dedup-Key`, `?dedup_key=`, JSON `dedup_key`; conflicting values → `400`). Same key within 24 h → stored once, notified once. Name the occurrence; never a static key.
- Answers: `202 {"accepted":true,"event_id":"..."}`, `400 invalid_event`, `404` (unknown/deleted/rotated), `413`, `429` + `Retry-After` (burst 10, then 1 per 2 s per source), `503` (retry with the same key).
- Account caps: 200/hour, 1,000/day (URL events past them are stored without notifying). Paused sources store without notifying. Each source keeps its last 100 events for 7 days.
- Webhook integrations receive `{"event":"EVENT_OCCURRED","event_id",…,"event_source_name","title","message","level","url","tags","data","occurred_at"}` signed like every alert (`X-Picokoi-Signature: v1=<hex>`).

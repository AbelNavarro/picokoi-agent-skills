# Picokoi Job Instrumentation and Event Recipes

Always store the ping URL in an environment variable or secret manager rather than committing `pk_...` into version control.

## Crontab

Source the secret from a root/user-only file (`chmod 600`) and chain with `&&` so the ping runs only on exit code 0:

```cron
0 3 * * * . /etc/picokoi-backup.env && /usr/local/bin/backup.sh && curl -fsS -m 10 --retry 5 --retry-connrefused "$PICOKOI_PING_URL"
```

## Shell Script (Success + Immediate Failure Signal)

```sh
#!/bin/sh
set -eu

if /usr/local/bin/run-report; then
  curl -fsS -m 10 --retry 5 --retry-connrefused "$PICOKOI_PING_URL"
else
  status=$?
  curl -fsS -m 10 --retry 5 --retry-connrefused "${PICOKOI_PING_URL}/fail" || true
  exit "$status"
fi
```

## Systemd Service + Timer

In the `.service` unit triggered by a `.timer`:

```ini
[Service]
Type=oneshot
EnvironmentFile=/etc/myapp/picokoi.env
ExecStart=/usr/local/bin/backup.sh
ExecStartPost=/usr/bin/curl -fsS -m 10 --retry 5 --retry-connrefused ${PICOKOI_PING_URL}
```

(`ExecStartPost` runs only when `ExecStart` succeeds.)

## GitHub Actions (Scheduled Workflow)

Only for workflows with `on: schedule`. Builds on push or pull request use an event source: see "GitHub Actions: CI Build Failed" below.

Store the ping URL as repository secret `PICOKOI_PING_URL` and add the official Marketplace action (`AbelNavarro/picokoi-ping-action@v1`) as the final step — it masks the URL and automatically pings success or `/fail` from `job.status`:

```yaml
- name: Ping Picokoi
  if: always()
  uses: AbelNavarro/picokoi-ping-action@v1
  with:
    ping-url: ${{ secrets.PICOKOI_PING_URL }}
```

Zero-action `curl` alternative:

```yaml
- name: Ping Picokoi on success
  if: success()
  run: curl -fsS -m 10 --retry 5 --retry-connrefused "${{ secrets.PICOKOI_PING_URL }}"

- name: Signal Picokoi on failure
  if: failure()
  run: curl -fsS -m 10 --retry 5 --retry-connrefused "${{ secrets.PICOKOI_PING_URL }}/fail"
```

## Python (Standard Library, No Dependencies)

```python
import os
import urllib.request

def ping_picokoi(failed: bool = False) -> None:
    url = os.environ["PICOKOI_PING_URL"].rstrip("/")
    if failed:
        url += "/fail"
    req = urllib.request.Request(url, method="POST")
    with urllib.request.urlopen(req, timeout=10):
        pass
```

## Node.js (Built-in `fetch`, Node 18+)

```js
async function pingPicokoi(failed = false) {
  const base = process.env.PICOKOI_PING_URL.replace(/\/$/, "");
  const url = failed ? `${base}/fail` : base;
  const res = await fetch(url, {
    method: "POST",
    signal: AbortSignal.timeout(10_000),
  });
  if (!res.ok) throw new Error(`Picokoi ping failed: ${res.status}`);
}
```

## Choosing `period_sec` and `grace_sec`

| Job cadence | Suggested `period_sec` | Suggested `grace_sec` |
|---|---|---|
| Every 5 minutes | `300` | `120` (2 min) |
| Hourly | `3600` | `600` (10 min) |
| Every 6 hours | `21600` | `1800` (30 min) |
| Daily (e.g. 03:00 backup) | `86400` | `3600` (1 h) |
| Weekly | `604800` | `7200` (2 h) |

Set `grace_sec` larger than the job's normal runtime variance (plus retries) so slow runs do not trigger false alerts.

---

# Event Notification Recipes

Store the event URL as `PICOKOI_EVENT_URL` (env var or CI secret). Use an `Idempotency-Key` that names the occurrence, never a fixed string. Full pages: `https://picokoi.com/recipes`.

## Shell: Notify When a Command Finishes

```bash
#!/usr/bin/env bash
# notify-done <command> [args...]
set -uo pipefail
log=$(mktemp); start=$(date +%s)
"$@" 2>&1 | tee "$log"; status=${PIPESTATUS[0]}
if [ "$status" -eq 0 ]; then level=success; result=finished; else level=error; result="failed (exit $status)"; fi
tail -n 20 "$log" | curl -fsS -m 10 --retry 5 --retry-connrefused --data-binary @- \
  -H "X-Picokoi-Title: $(basename "$1") $result" \
  -H "Idempotency-Key: run-$(hostname)-$$-$start" \
  "$PICOKOI_EVENT_URL?level=$level" > /dev/null || true
rm -f "$log"; exit "$status"
```

## Python (Standard Library)

```python
import json, os, urllib.request

def notify(title, message="", *, level="info", url=None, data=None, key=None):
    endpoint = os.environ.get("PICOKOI_EVENT_URL")
    if not endpoint:
        return
    body = {"title": title, "message": message, "level": level}
    if url:
        body["url"] = url
    if data:
        body["data"] = data
    req = urllib.request.Request(endpoint, data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"}, method="POST")
    if key:
        req.add_header("Idempotency-Key", key)
    try:
        urllib.request.urlopen(req, timeout=10).close()
    except OSError:
        pass  # never break the caller over a notification

# notify("New signup", "Plan: pro", level="success", key=f"signup-{user.id}")
```

## Node.js (Built-in `fetch`)

```js
export async function notify(title, { message = "", level = "info", url, data, key } = {}) {
  const endpoint = process.env.PICOKOI_EVENT_URL;
  if (!endpoint) return;
  try {
    await fetch(endpoint, {
      method: "POST",
      headers: { "Content-Type": "application/json", ...(key && { "Idempotency-Key": key }) },
      body: JSON.stringify({ title, message, level, url, data }),
      signal: AbortSignal.timeout(10_000),
    });
  } catch {} // never break the caller over a notification
}
```

## GitHub Actions: CI Build Failed (push, pull request)

Create an event source (`create_event_source`, or `POST /v1/trial/event-sources`), store its URL as repository secret `PICOKOI_EVENT_URL`, and add one last step to the existing CI job. Don't add a schedule or a new workflow:

```yaml
      - name: Notify Picokoi
        if: always()
        uses: AbelNavarro/picokoi-ping-action@v1
        with:
          event-url: ${{ secrets.PICOKOI_EVENT_URL }}
```

A failed build sends one event (`CI failed: owner/repo (branch)`, level `error`, with commit, trigger, job and a link to the run); passing builds send nothing unless `notify-on: always`. One event per job and run attempt. Pull requests from forks get no secrets and skip with a warning. To verify, trigger a run with `notify-on: always` (or let a real build fail) and check the event source's `event_count_total`.

## GitHub Actions: Deploy Finished or Failed

The action above with `event-url` and `notify-on: always` reports every deploy. Without the action:

```yaml
      - name: Notify Picokoi
        if: always()
        env:
          PICOKOI_EVENT_URL: ${{ secrets.PICOKOI_EVENT_URL }}
          STATUS: ${{ job.status }}
        run: |
          if [ "$STATUS" = success ]; then level=success; else level=error; fi
          jq -n --arg title "Deploy $STATUS: $GITHUB_REPOSITORY" \
                --arg message "$GITHUB_REF_NAME @ ${GITHUB_SHA::7} by $GITHUB_ACTOR" \
                --arg level "$level" \
                --arg url "$GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID" \
                '{title: $title, message: $message, level: $level, url: $url}' |
          curl -fsS -m 10 --retry 5 --retry-connrefused --data-binary @- \
            -H "Content-Type: application/json" \
            -H "Idempotency-Key: deploy-$GITHUB_RUN_ID-$GITHUB_RUN_ATTEMPT" \
            "$PICOKOI_EVENT_URL"
```

## n8n / Zapier

HTTP Request node (Zapier: Webhooks by Zapier → POST, payload type JSON) to the event URL with header `Idempotency-Key: order-{{ $json.id }}` and body `{"title":"New order #{{ $json.id }}","message":"…","level":"success"}`. A small JSON webhook can also point straight at the event URL: unknown top-level keys land in `data` (≤ 4 KiB).

## Database Watcher (New Signups, No App Changes)

```sh
#!/bin/sh
# cron: * * * * *  — one event whenever the user count grows
set -eu
state=/var/lib/signup-watcher/last_count; mkdir -p "$(dirname "$state")"
count=$(psql -tAc "SELECT count(*) FROM users")
prev=$(cat "$state" 2>/dev/null || echo "$count")
if [ "$count" -gt "$prev" ]; then
  curl -fsS -m 10 --retry 5 --retry-connrefused \
    -H "Content-Type: application/json" \
    -H "Idempotency-Key: user-count-$count" \
    -d "{\"title\":\"New signup\",\"message\":\"$count users in total\",\"level\":\"success\",\"data\":{\"users\":$count}}" \
    "$PICOKOI_EVENT_URL"
fi
echo "$count" > "$state"
```
If the send fails, `set -e` exits before saving the count, so the next run retries with the same key.

# Picokoi Job Instrumentation Recipes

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

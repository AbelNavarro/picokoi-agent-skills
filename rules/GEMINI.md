# Picokoi Monitoring Rules

Picokoi monitors cron jobs, CI pipelines, backups, and other scheduled tasks by heartbeat.

- **Remote MCP server:** `https://picokoi.com/mcp` (OAuth 2.1 or `Authorization: Bearer pko_...`).
- **No-account trial API:** `POST https://picokoi.com/v1/trial/checks` creates a working heartbeat check with no sign-up, returning `ping_url`, `trial_token` (`pkt_...`), and `claim_url` (`https://picokoi.com/claim#pkt_...`). Pass `Authorization: Bearer pkt_...` on further creations to group up to 10 jobs under one claim link.
- **Full workflows and recipes:** Read `skills/picokoi/SKILL.md` (and `skills/picokoi/references/`).
- **Rules:**
  - Heartbeat monitoring only (interval or 5-field UTC cron, grace >= 60 s; no active website URL probing).
  - Never commit ping URLs (`pk_...`), API tokens (`pko_...`), or trial tokens (`pkt_...`).
  - Never fake verification by manually curling the ping URL; run the actual job and confirm the ping arrived.
  - `UNKNOWN` means Picokoi itself was degraded during the expected arrival window (not a job failure).

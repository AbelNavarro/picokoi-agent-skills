# Picokoi Agent Skill & Plugins

Official [Agent Skill](https://agentskills.io) and plugin bundle for **[Picokoi](https://picokoi.com)** — notifications for scripts, applications and AI agents, plus heartbeat monitoring for scheduled jobs.

Picokoi covers three cases with the same channels, configured once (your account email with no SMTP setup, Slack, Discord, Microsoft Teams, Telegram, or a signed webhook):

- **Events — notify me when something happens:** a script, app, CI job or the agent itself sends one HTTP request to its event URL (`https://ping.picokoi.com/e/pke_...`) or calls `send_event` ("notify me when you finish", "tell me on every new signup").
- **Failures — notify me when something goes wrong:** send an event with `"level":"error"`, or call `<ping_url>/fail` from a failing job.
- **Heartbeats — notify me when something stops happening:** a job requests its ping URL after each run; if a ping is late, Picokoi alerts. When Picokoi itself is degraded, affected checks report `UNKNOWN` instead of false `DOWN` alerts.

More: [picokoi.com/notifications](https://picokoi.com/notifications) (event notifications) and [picokoi.com/why-unknown](https://picokoi.com/why-unknown) (heartbeats).

## Works even without a Picokoi account

With the `picokoi` skill installed, a coding agent can:
1. Find where the event happens (a deploy step, a signup handler, the end of a long script) or the scheduled jobs in your repository (read-only), and propose the change.
2. Create a working trial with no signup or token:
   ```bash
   # Event notifications: returns event_url (https://ping.picokoi.com/e/pke_...)
   curl -sS https://picokoi.com/v1/trial/event-sources -d '{"name":"deploys"}'
   # Heartbeat check for a scheduled job: returns ping_url
   curl -sS https://picokoi.com/v1/trial/checks -d '{"name":"nightly-backup","cron":"0 3 * * *"}'
   ```
   Up to 10 checks and event sources share one trial bundle with `Authorization: Bearer pkt_...`.
3. Store the URL in an environment variable or secret, trigger one real run, and confirm Picokoi received the event or ping.
4. Hand you **one** claim link (`https://picokoi.com/claim#...`).

A trial proves ingestion right away, but **notifies no one until you claim it**: open the claim link, sign in with Google or GitHub, and keep every item with the exact same URLs. New accounts get their sign-in email as an alert channel automatically (up to 50 emails per account per 24 h); add Slack, Discord, Teams, Telegram or a webhook whenever you like.

Humans can also try both modes in a browser without an account at **https://picokoi.com/try** (events: `https://picokoi.com/try?kind=event`).

If you already have a Picokoi account, the bundled remote MCP server (`https://picokoi.com/mcp`) connects over OAuth 2.1 (or a `pko_...` bearer token for headless/CI environments) with 21 tools (13 for heartbeat checks, 8 for event notifications: `send_event`, event sources and their URLs).

## Network endpoints and data

Everything goes to Picokoi's own service, which the plugin's MCP server also belongs to:

- `https://picokoi.com/mcp`: the remote MCP server (OAuth 2.1).
- `https://picokoi.com/v1/...`: the REST API the skill calls with `curl` when no MCP connection is available (no-account trial checks, or a `pko_...` token the user provides).
- `https://ping.picokoi.com/<token>`: the ping URL the skill wires into the user's job; the job, not the agent, requests it after each run.
- `https://ping.picokoi.com/e/<token>`: the event URL (`pke_...`) the skill wires into the user's script, app or CI job; the producer posts events to it.

What is sent: check names, schedules and grace periods, pings, event source names, and the events producers send (title, message, level, link, data). Picokoi keeps checks and event sources until they are deleted, pings for 7 days, and events for 7 days (at most 100 per source). Details: [privacy policy](https://picokoi.com/privacy) and [terms](https://picokoi.com/terms). Support: [picokoi.com/help#support](https://picokoi.com/help#support).

---

## Installation

### One-click Remote MCP Install

Picokoi's remote MCP server (`https://picokoi.com/mcp`, OAuth 2.1, listed in the official MCP Registry as `com.picokoi/picokoi`):

- **Cursor:** [Add Picokoi to Cursor](https://cursor.com/en-US/install-mcp?name=picokoi&config=eyJ1cmwiOiJodHRwczovL3BpY29rb2kuY29tL21jcCJ9)
- **VS Code:** [Install Picokoi in VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522picokoi%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fpicokoi.com%252Fmcp%2522%257D)
- **Claude Code:** `claude mcp add --transport http picokoi https://picokoi.com/mcp`

### Universal Agent Skill (`skills` CLI)

Works with Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Copilot, Windsurf, OpenCode, and other Agent Skills clients:

```bash
npx skills add AbelNavarro/picokoi-agent-skills
```

### Claude Code (Plugin + Remote MCP + Skill)

```bash
claude plugin marketplace add AbelNavarro/picokoi-agent-skills
claude plugin install picokoi@picokoi
```

Or connect only the remote MCP server directly:

```bash
claude mcp add --transport http picokoi https://picokoi.com/mcp
```

### Google Antigravity (Plugin + Remote MCP + Skill)

```bash
agy plugin install https://github.com/AbelNavarro/picokoi-agent-skills
```

### Gemini CLI (Extension + Remote MCP + Context)

```bash
gemini extensions install https://github.com/AbelNavarro/picokoi-agent-skills
```

### OpenAI Codex (Remote MCP + Skill)

```bash
npx skills add AbelNavarro/picokoi-agent-skills
codex mcp add picokoi --url https://picokoi.com/mcp
```

---

## What's Included

| Path | Purpose |
|---|---|
| `skills/picokoi/SKILL.md` | Agent Skill: event notifications and job discovery, no-account trial & claim, MCP/REST workflows, verification & secret guardrails |
| `skills/picokoi/references/api-and-mcp.md` | Complete reference for all 21 MCP tools, event URLs, and `/v1` + `/v1/trial` REST endpoints |
| `skills/picokoi/references/job-recipes.md` | Instrumentation snippets for crontab, shell, systemd, GitHub Actions (scheduled workflows and CI builds on push), Python, and Node.js |
| `.claude-plugin/` | Claude Code plugin (with inline remote MCP server) and marketplace manifests |
| `plugin.json` + `mcp_config.json` | Google Antigravity plugin and remote MCP configuration |
| `gemini-extension.json` + `rules/GEMINI.md` | Gemini CLI extension manifest and shared rules |
| `llms-install.md` | Remote MCP setup steps for coding agents such as Cline |

## CI notifications

Failed CI builds are reported to [Picokoi](https://picokoi.com/?utm_source=github&utm_medium=readme&utm_campaign=picokoi-agent-skills) as events by [picokoi-ping-action](https://github.com/AbelNavarro/picokoi-ping-action).

## Links

- Website & sign-in (Google or GitHub): https://picokoi.com
- Event notifications: https://picokoi.com/notifications
- Documentation: https://picokoi.com/help
- Agent index (`llms.txt`): https://picokoi.com/llms.txt
- Service status: https://picokoi.com/status
- Support: contact@picokoi.com
- Privacy policy: https://picokoi.com/privacy
- Glama MCP listing: https://glama.ai/mcp/connectors/com.picokoi/picokoi
- Setup guide for coding agents (Cline and others): [`llms-install.md`](llms-install.md)

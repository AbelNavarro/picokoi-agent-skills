# Picokoi Agent Skill & Plugins

Official [Agent Skill](https://agentskills.io) and plugin bundle for **[Picokoi](https://picokoi.com)** — cron and heartbeat monitoring for scheduled jobs, CI pipelines, and backups.

A job requests its unique ping URL after it runs; if a ping is late or reports failure (`/fail`), Picokoi alerts your account email, Slack, Discord, Microsoft Teams, Telegram, or a signed webhook. When Picokoi itself is degraded, affected checks report `UNKNOWN` instead of false `DOWN` alerts.

## Works even without a Picokoi account

With the `picokoi` skill installed, a coding agent can:
1. Scan your repository for scheduled jobs (read-only) and propose checks.
2. Create working heartbeat checks via `POST https://picokoi.com/v1/trial/checks` — no signup or token needed (attach up to 10 jobs to one trial bundle using `Authorization: Bearer pkt_...`).
3. Wire each ping line into your job, run it, and confirm the real ping arrived.
4. Hand you **one** claim link (`https://picokoi.com/claim#...`): sign in with Google to keep every check with the exact same ping URL and add alerts.

Humans can also test directly in a browser without an account at **https://picokoi.com/try**.

If you already have a Picokoi account, the bundled remote MCP server (`https://picokoi.com/mcp`) connects over OAuth 2.1 (or a `pko_...` bearer token for headless/CI environments) with 13 tools.

## Network endpoints and data

Everything goes to Picokoi's own service, which the plugin's MCP server also belongs to:

- `https://picokoi.com/mcp`: the remote MCP server (OAuth 2.1).
- `https://picokoi.com/v1/...`: the REST API the skill calls with `curl` when no MCP connection is available (no-account trial checks, or a `pko_...` token the user provides).
- `https://ping.picokoi.com/<token>`: the ping URL the skill wires into the user's job; the job, not the agent, requests it after each run.

What is sent: check names, schedules and grace periods, and pings. Picokoi keeps checks until they are deleted, and pings for 7 days. Details: [privacy policy](https://picokoi.com/privacy) and [terms](https://picokoi.com/terms). Support: [picokoi.com/help#support](https://picokoi.com/help#support).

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
| `skills/picokoi/SKILL.md` | Agent Skill: job discovery, no-account trial & claim, MCP/REST workflows, verification & secret guardrails |
| `skills/picokoi/references/api-and-mcp.md` | Complete reference for all 13 MCP tools and `/v1` + `/v1/trial` REST endpoints |
| `skills/picokoi/references/job-recipes.md` | Instrumentation snippets for crontab, shell, systemd, GitHub Actions, Python, and Node.js |
| `.claude-plugin/` | Claude Code plugin (with inline remote MCP server) and marketplace manifests |
| `plugin.json` + `mcp_config.json` | Google Antigravity plugin and remote MCP configuration |
| `gemini-extension.json` + `rules/GEMINI.md` | Gemini CLI extension manifest and shared rules |
| `llms-install.md` | Remote MCP setup steps for coding agents such as Cline |

## Links

- Website & sign-in: https://picokoi.com
- Documentation: https://picokoi.com/help
- Agent index (`llms.txt`): https://picokoi.com/llms.txt
- Service status: https://picokoi.com/status
- Support: contact@picokoi.com
- Privacy policy: https://picokoi.com/privacy
- Glama MCP listing: https://glama.ai/mcp/connectors/com.picokoi/picokoi
- Setup guide for coding agents (Cline and others): [`llms-install.md`](llms-install.md)

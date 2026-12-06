# Installing Picokoi's MCP server (guide for coding agents such as Cline)

Picokoi is a hosted service: there is nothing to clone, build or run locally. The MCP server is remote, at `https://picokoi.com/mcp` (Streamable HTTP). It needs a bearer token: an OAuth 2.1 access token, or a Picokoi API token (`pko_…`).

## Option A: API token (works in every client)

1. Ask the user to sign in at https://picokoi.com, open **Settings → API tokens**, create a token, and give it to you. Treat it as a secret: never commit it or echo it back.
2. Add this entry under `mcpServers` in the MCP settings file (for Cline: `cline_mcp_settings.json`). Keep `"type": "streamableHttp"`; without it Cline falls back to the legacy SSE transport.

```json
{
  "mcpServers": {
    "picokoi": {
      "type": "streamableHttp",
      "url": "https://picokoi.com/mcp",
      "headers": {
        "Authorization": "Bearer pko_REPLACE_WITH_THE_USERS_TOKEN"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Check the connection by calling the `get_account` tool, then `list_checks` or `list_event_sources`.

## Option B: OAuth (clients with remote-server OAuth)

If the client can authorize remote MCP servers in a browser, configure only the URL `https://picokoi.com/mcp` with no headers. The server answers `401` with `WWW-Authenticate` resource metadata; the client discovers the OAuth server, registers itself (Dynamic Client Registration or a Client ID Metadata Document) and opens Picokoi's consent page, where the user signs in with Google or GitHub.

## No account yet?

The MCP server needs an account, but a trial does not. With a shell, create an event source (notify me when something happens) or a heartbeat check (tell me when a scheduled job stops) without signing up:

```bash
# Event notifications: returns event_url (https://ping.picokoi.com/e/pke_...)
curl -sS https://picokoi.com/v1/trial/event-sources -d '{"name":"deploys"}'

# Heartbeat check for a scheduled job: returns ping_url
curl -sS https://picokoi.com/v1/trial/checks -d '{"name":"nightly-backup","cron":"0 3 * * *"}'
```

Store the returned URL in an environment variable or secret, trigger one real run (the script sends its event, or the job pings), and give the user `claim_url`. Add `-H "Authorization: Bearer pkt_..."` to further creations to put up to 10 items behind one claim link.

A trial proves ingestion right away but notifies no one until it is claimed: the user opens `claim_url`, signs in with Google or GitHub, and keeps the same URLs; their sign-in email becomes an alert channel automatically, and Slack, Discord, Teams, Telegram or webhooks can be added. The `picokoi` skill in `skills/picokoi/SKILL.md` describes the full workflow; humans can compare both modes at https://picokoi.com/notifications and https://picokoi.com/try.

## Tools

21 tools: `create_check`, `list_checks`, `get_check`, `update_check`, `delete_check`, `pause_check`, `resume_check`, `get_ping_url`, `rotate_ping_url`, `verify_check_ping`, `list_integrations`, `send_test_notification`, `get_account`, plus event notifications: `send_event`, `list_event_sources`, `get_event_source`, `create_event_source`, `update_event_source`, `delete_event_source`, `get_event_url`, `rotate_event_url`. Reference: `skills/picokoi/references/api-and-mcp.md`.

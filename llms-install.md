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

3. Check the connection by calling the `get_account` tool, then `list_checks`.

## Option B: OAuth (clients with remote-server OAuth)

If the client can authorize remote MCP servers in a browser, configure only the URL `https://picokoi.com/mcp` with no headers. The server answers `401` with `WWW-Authenticate` resource metadata; the client discovers the OAuth server, registers itself (Dynamic Client Registration or a Client ID Metadata Document) and opens Picokoi's consent page, where the user signs in with Google.

## No account yet?

The MCP server needs an account, but a check does not. With a shell, create one without signing up:

```bash
curl -sS https://picokoi.com/v1/trial/checks -d '{"name":"nightly-backup","cron":"0 3 * * *"}'
```

Add the returned `curl` line to the end of the job, run the job once, and give the user `claim_url`. Signing in there keeps the check with the same ping URL and adds alerts. The `picokoi` skill in `skills/picokoi/SKILL.md` describes the full workflow.

## Tools

13 tools: `create_check`, `list_checks`, `get_check`, `update_check`, `delete_check`, `pause_check`, `resume_check`, `get_ping_url`, `rotate_ping_url`, `verify_check_ping`, `list_integrations`, `send_test_notification`, `get_account`. Reference: `skills/picokoi/references/api-and-mcp.md`.

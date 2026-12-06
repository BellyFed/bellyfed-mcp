# Connect BellyFed to Google Gemini CLI

BellyFed ships a `gemini-extension.json` manifest at the root of this repository for Google Gemini CLI's Streamable HTTP MCP transport (`httpUrl`) with OAuth 2.1 discovery.

> [!NOTE]
> Packaged for Gemini CLI and awaiting live verification.

## Install as an extension

```bash
gemini extensions install https://github.com/BellyFed/bellyfed-mcp
```

Then start a Gemini CLI session and authenticate:

```text
/mcp auth bellyfed
```

Your browser opens `app.bellyfed.com/connect-app`. Sign in to BellyFed, review the requested permissions, tick any required acknowledgment checkboxes, and choose **Approve**.

## Or add the remote MCP server directly

```bash
gemini mcp add --transport http bellyfed https://mcp.bellyfed.com/mcp
```

Manual `settings.json` equivalent (`~/.gemini/settings.json` or `.gemini/settings.json`):

```json
{
  "mcpServers": {
    "bellyfed": {
      "httpUrl": "https://mcp.bellyfed.com/mcp",
      "oauth": {
        "enabled": true
      }
    }
  }
}
```

Use `httpUrl` (Streamable HTTP) rather than `url` (SSE).

## Try it

- "Show my saved trips in BellyFed."
- "Check this three-day itinerary for travel hours and pacing using BellyFed."
- "Search BellyFed for ramen spots in Osaka."

## Manage access

Review or revoke the connection at any time at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

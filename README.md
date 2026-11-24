# BellyFed MCP Connector

Connect your AI assistant to your BellyFed account over Streamable HTTP and OAuth 2.1.

## Connector URL

```text
https://mcp.bellyfed.com/mcp
```

No API key or static token is needed. BellyFed uses OAuth 2.1 with PKCE and Dynamic Client Registration. You sign in to your BellyFed account, review every requested permission, and approve only what you want.

## Quick setup by assistant

| Assistant | How to connect | Guide |
| --- | --- | --- |
| **ChatGPT** | Add custom connector `https://mcp.bellyfed.com/mcp` with OAuth | [ChatGPT guide](docs/clients/chatgpt.md) |
| **Codex** | `codex mcp add bellyfed --url https://mcp.bellyfed.com/mcp` then `codex mcp login bellyfed` | [Codex guide](docs/clients/codex.md) |
| **Claude.ai / Claude Desktop** | Add custom connector `https://mcp.bellyfed.com/mcp` | [Claude guide](docs/clients/claude.md) |
| **Claude Code** | `claude mcp add --transport http bellyfed https://mcp.bellyfed.com/mcp` | [Claude guide](docs/clients/claude.md) |
| **Grok / Grok CLI** | Add `https://mcp.bellyfed.com/mcp` as a custom connector or HTTP MCP server | [Grok guide](docs/clients/grok.md) |
| **OpenCode** | `opencode mcp add --url https://mcp.bellyfed.com/mcp bellyfed` then `opencode mcp auth bellyfed` | [OpenCode guide](docs/clients/opencode.md) |
| **Cursor, Antigravity, VS Code & other MCP clients** | Point Streamable HTTP transport to `https://mcp.bellyfed.com/mcp` | [Other clients](docs/clients/other-clients.md) |

## What a connected assistant can do

Your assistant can use only the permissions you approve on the BellyFed consent screen:

- **Trips:** list saved trips, read trip summaries, ask questions about a trip, check an itinerary, draft and create trips (after your confirmation), and update trip stops or shared prep lists with Undo.
- **Trip spending:** read trip spending summaries and record reviewed trip expenses with Undo.
- **Private food records:** search restaurant branches, read your private food records and photos, and save reviewed private verdicts, notes, and photos with Undo.
- **Places and dishes:** search public places and dishes.
- **Profile:** read your display profile.

### What it can never do

- Make payments.
- Publish anything publicly for you.
- Use a permission you did not approve.

## Requirements

- You need an active BellyFed account before connecting. Joining the waitlist alone does not create an account.
- You can inspect or revoke any connected assistant at any time at [Connected Apps](https://app.bellyfed.com/settings/connected-apps). Revoking access blocks the assistant's next request right away while keeping everything saved in BellyFed.

## What is in this repository

BellyFed runs the hosted MCP server at `https://mcp.bellyfed.com/mcp`. This repository holds the public connector kit:

- `.mcp.json` — standard Streamable HTTP server descriptor.
- `plugin.json` — portable agent plugin manifest.
- `skills/bellyfed/SKILL.md` — shared assistant instructions for safe reviews, confirmations, retries, and Undo.
- `assets/logo.png` — BellyFed icon for compatible plugin hosts.
- `docs/clients/` — tested connection steps for each supported assistant.
- `docs/troubleshooting.md` — OAuth discovery details, scopes, local callbacks, and recovery steps.

## Help and policies

- Help page: https://www.bellyfed.com/help/connected-apps
- Manage connections: https://app.bellyfed.com/settings/connected-apps
- Privacy policy: https://www.bellyfed.com/privacy
- Terms of service: https://www.bellyfed.com/terms

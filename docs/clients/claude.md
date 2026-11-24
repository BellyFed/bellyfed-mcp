# Connect BellyFed to Claude

BellyFed works with **Claude.ai**, **Claude Desktop**, and **Claude Code**.

## Claude.ai and Claude Desktop

1. Open **Settings → Connectors** in Claude.
2. Select **Add custom connector**.
3. Enter:
   - **Name:** `BellyFed`
   - **Remote MCP server URL:** `https://mcp.bellyfed.com/mcp`
4. Click **Connect**.
5. Sign in to your BellyFed account, review the permissions, and select **Approve**.

## Claude Code (CLI)

### Option 1: Direct MCP server

```bash
claude mcp add --transport http --scope user bellyfed https://mcp.bellyfed.com/mcp
```

Then run `/mcp` inside Claude Code (or authenticate when prompted), sign in to BellyFed, review the permissions, and select **Approve**.

Check status at any time:

```bash
claude mcp list
```

### Option 2: Claude Code Plugin (MCP + shared skill)

Install the plugin bundle so Claude Code also loads BellyFed's review, confirmation, and Undo skill:

```bash
claude plugin marketplace add BellyFed/bellyfed-mcp
claude plugin install bellyfed@bellyfed-mcp
```

### Fixed callback port fallback

If an older setup requires a fixed local callback port, add `--callback-port 8787`:

```bash
claude mcp add --transport http --scope user --callback-port 8787 bellyfed https://mcp.bellyfed.com/mcp
```

## Notes

- Claude supports incremental permission step-up: if you first approve read-only access and later ask Claude to edit a trip or save a private food entry, BellyFed prompts for the extra permission before running the write.
- Manage or revoke access at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

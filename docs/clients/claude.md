# Connect BellyFed to Claude

BellyFed works with **Claude.ai**, **Claude Code** and the **Claude desktop app's Code tab**.

## Claude.ai

1. Open **Plugins** in Claude, select **Add**, then **Add custom connector**.
2. Enter:
   - **Name:** `BellyFed`
   - **MCP server URL:** `https://mcp.bellyfed.com/mcp`
3. Select **Continue**. Claude detects BellyFed's sign-in by itself; keep **Sign in now** and **Register automatically**.
4. Select **Add**, sign in to your BellyFed account, review the permissions, and select **Approve**.

The first connection may ask only to search places and dishes. If Claude later shows **Allow additional access to continue** and **Reconnect** does not open BellyFed's page, remove BellyFed under **Settings → Connectors**, add it again, and approve trip reading on BellyFed's page.

## Claude Code (CLI)

### Option 1: Direct MCP server

```bash
claude mcp add --transport http --scope user bellyfed https://mcp.bellyfed.com/mcp
```

Then run `/mcp` inside Claude Code, or run `claude mcp login bellyfed` in a terminal. Sign in to BellyFed, review the permissions, and select **Approve**. Claude Code asks for every BellyFed permission at once.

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

## Claude desktop app (Code tab)

The Code tab uses the same MCP servers as Claude Code.

1. Add BellyFed with the Claude Code command above, or ask Claude in a Code session to add it.
2. Type `/mcp` in a Code session, select `bellyfed`, and sign in.
3. Your browser opens BellyFed. Sign in, review the permissions, and select **Approve**. Then go back to the app.

## Notes

- Claude supports incremental permission step-up: if you first approve read-only access and later ask Claude to edit a trip or save a private food entry, BellyFed prompts for the extra permission before running the write.
- Manage or revoke access at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

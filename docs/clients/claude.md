# Connect BellyFed to Claude

BellyFed works with **Claude.ai** and **Claude Code**. The **Claude desktop app** cannot finish BellyFed sign-in yet: BellyFed does not yet accept the address the desktop app returns to after sign-in. A fix is in progress. Until it ships, use Claude.ai in your browser or Claude Code in a terminal.

## Claude.ai

1. Open **Plugins** in Claude, select **Add**, then **Add custom connector**.
2. Enter:
   - **Name:** `BellyFed`
   - **MCP server URL:** `https://mcp.bellyfed.com/mcp`
3. Select **Continue**. Claude detects BellyFed's sign-in by itself; keep **Sign in now** and **Register automatically**.
4. Select **Add**, sign in to your BellyFed account, review the permissions, and select **Approve**.

The first connection asks only to search places and dishes. The first time you ask about your trips, Claude shows **Allow additional access to continue**. Select **Reconnect** and approve trip reading on BellyFed's page.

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

## Notes

- Claude supports incremental permission step-up: if you first approve read-only access and later ask Claude to edit a trip or save a private food entry, BellyFed prompts for the extra permission before running the write.
- Manage or revoke access at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

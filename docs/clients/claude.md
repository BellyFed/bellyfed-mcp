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

## Claude Code (CLI) and the Claude desktop app's Code tab

The Code tab uses the same MCP servers and plugins as Claude Code. Pick **one** of the two options below, not both: the plugin already contains the `bellyfed` server, so installing both gives you two copies of the same server.

### Recommended: Claude Code plugin (MCP server + shared skill)

The plugin installs the BellyFed MCP server and BellyFed's review, confirmation, and Undo skill.

1. Check whether BellyFed is already installed:

   ```bash
   claude mcp list
   claude plugin list
   ```

   If `plugin:bellyfed:bellyfed` is listed, skip to step 3. If a plain `bellyfed` server is listed, see [Removing a duplicate server](#removing-a-duplicate-server).

2. Install the plugin:

   ```bash
   claude plugin marketplace add BellyFed/bellyfed-mcp
   claude plugin install bellyfed@bellyfed-mcp
   ```

3. Sign in (only you can do this; an AI agent cannot start it for you):
   1. Start a new Claude Code session, or a new session in the Code tab, so the plugin loads.
   2. Type `/mcp` and pick `plugin:bellyfed:bellyfed`.
   3. Your browser opens BellyFed at `app.bellyfed.com/connect-app`. Sign in, review the permissions, and select **Approve**. Then go back to Claude.

You need an active BellyFed account. Joining the waitlist does not create one.

### Alternative: server only (no skill)

Use this only if you do not want the plugin's skill, and only instead of the plugin:

```bash
claude mcp add --transport http --scope user bellyfed https://mcp.bellyfed.com/mcp
```

Then run `/mcp` inside Claude Code and pick `bellyfed`, or run `claude mcp login bellyfed` in a terminal. Sign in to BellyFed, review the permissions, and select **Approve**. Claude Code asks for every BellyFed permission at once.

If an older setup requires a fixed local callback port, add `--callback-port 8787`:

```bash
claude mcp add --transport http --scope user --callback-port 8787 bellyfed https://mcp.bellyfed.com/mcp
```

### Removing a duplicate server

If `claude mcp list` shows both `bellyfed` and `plugin:bellyfed:bellyfed`, you have two copies. Keep the plugin and remove the plain server:

```bash
claude mcp get bellyfed
claude mcp remove bellyfed --scope user
```

Use the scope that `claude mcp get bellyfed` reports.

## Notes

- Claude supports incremental permission step-up: if you first approve read-only access and later ask Claude to edit a trip or save a private food entry, BellyFed prompts for the extra permission before running the write.
- Manage or revoke access at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

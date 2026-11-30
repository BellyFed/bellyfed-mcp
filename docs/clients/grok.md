# Connect BellyFed to Grok

## Grok.com (web custom connector)

1. Open **Connectors** in Grok.
2. Add a custom MCP connector with URL:

```text
https://mcp.bellyfed.com/mcp
```

3. Complete BellyFed OAuth sign-in, review the requested permissions, and select **Approve**.

BellyFed recognizes Grok's OAuth callback (`https://grok.com/connectors-oauth-exchange-code`) as a first-class connector family.

Grok asks for every BellyFed permission at once, including changing trips and recording spending. BellyFed's page lists each one before you approve. After that, BellyFed shows as **Connected** under **Connect Apps → Custom**.

## Grok CLI

Add BellyFed as a Streamable HTTP server:

```bash
grok mcp add --transport http bellyfed https://mcp.bellyfed.com/mcp
```

Sign in: open Grok, run `/mcps` (or `/connectors`), select **bellyfed**, and press `i`. Approve on BellyFed's page in your browser.

Verify the entry:

```bash
grok mcp list
grok mcp doctor bellyfed
```

A healthy connection reports "handshake OK" and 35 tools.

Or add it directly to `~/.grok/config.toml`:

```toml
[mcp_servers.bellyfed]
url = "https://mcp.bellyfed.com/mcp"
enabled = true
```

## Grok Bot and custom agent runtimes

Any bot runtime that implements MCP Streamable HTTP plus OAuth 2.1 (PKCE + Dynamic Client Registration) can connect directly to `https://mcp.bellyfed.com/mcp` using an HTTPS callback or a loopback callback (`http://127.0.0.1:<port>/...`, `http://[::1]:<port>/...`, or `http://localhost:<port>/...`).

If a specific CLI or bot runtime supports stdio MCP servers but does not complete browser OAuth itself, bridge it with `mcp-remote`:

```bash
grok mcp add bellyfed -- npx -y mcp-remote https://mcp.bellyfed.com/mcp
```

## Notes

- Manage or revoke access at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

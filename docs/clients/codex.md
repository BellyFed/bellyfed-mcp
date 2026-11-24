# Connect BellyFed to Codex

Codex CLI connects directly to BellyFed over Streamable HTTP with OAuth and Dynamic Client Registration.

## Codex CLI

1. Add the BellyFed MCP server:

```bash
codex mcp add bellyfed --url https://mcp.bellyfed.com/mcp
```

2. Authenticate with your BellyFed account:

```bash
codex mcp login bellyfed
```

3. Your browser opens BellyFed. Sign in, review the permissions, tick any required acknowledgment boxes, and select **Approve**.
4. Verify the connection:

```bash
codex mcp list
```

### Requesting specific permissions

By default, Codex requests the permissions advertised by BellyFed's OAuth discovery document. To request a smaller set, pass `--scopes`:

```bash
codex mcp login bellyfed --scopes bellyfed.profile.read,bellyfed.trips.read,bellyfed.places.read
```

## Config file (`~/.codex/config.toml`)

```toml
[mcp_servers.bellyfed]
url = "https://mcp.bellyfed.com/mcp"
enabled = true
```

## Codex desktop app

If you use BellyFed as a registered OpenAI app in Codex desktop, connect it on the same OpenAI account used by your Codex session. Avoid connecting both a registered OpenAI app and a duplicate raw MCP entry with the same name so credentials stay clean.

## Notes

- Codex uses a loopback callback on `http://127.0.0.1:<port>/callback/...`, which BellyFed accepts natively.
- Start a fresh task after connecting or changing permissions so Codex refreshes its tool catalog.
- Manage or revoke access at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

# Connect BellyFed to Other MCP Clients

BellyFed implements standard MCP Streamable HTTP with OAuth 2.1 (PKCE S256) and RFC 7591 Dynamic Client Registration.

## One-click install (Cursor & VS Code)

- [Install in Cursor](https://cursor.com/en/install-mcp?name=bellyfed&config=eyJ1cmwiOiJodHRwczovL21jcC5iZWxseWZlZC5jb20vbWNwIn0%3D)
- [Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=bellyfed&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.bellyfed.com%2Fmcp%22%7D)
- [Install in VS Code Insiders](https://insiders.vscode.dev/redirect/mcp/install?name=bellyfed&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.bellyfed.com%2Fmcp%22%7D&quality=insiders)

## Google Gemini CLI

Gemini CLI uses `httpUrl` (Streamable HTTP) instead of `url` (SSE). Install the extension directly or use `gemini mcp add` — see the [Gemini CLI guide](gemini.md).

## Standard MCP JSON (`.mcp.json`)

Works in Cursor (`~/.cursor/mcp.json`), Antigravity, Windsurf, and other hosts that support remote Streamable HTTP MCP servers:

```json
{
  "mcpServers": {
    "bellyfed": {
      "type": "streamable-http",
      "url": "https://mcp.bellyfed.com/mcp"
    }
  }
}
```

Some hosts expect `"type": "http"` instead of `"type": "streamable-http"`:

```json
{
  "mcpServers": {
    "bellyfed": {
      "type": "http",
      "url": "https://mcp.bellyfed.com/mcp"
    }
  }
}
```

## VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "bellyfed": {
      "type": "http",
      "url": "https://mcp.bellyfed.com/mcp"
    }
  }
}
```

## Stdio-only clients (`mcp-remote` bridge)

If your client only supports local stdio MCP servers or does not support remote OAuth yet, use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote). The examples pin version `0.19.0`, which has npm build provenance and no install scripts. Pin a version you have checked rather than taking the newest release:

```json
{
  "mcpServers": {
    "bellyfed": {
      "command": "npx",
      "args": ["-y", "mcp-remote@0.19.0", "https://mcp.bellyfed.com/mcp"]
    }
  }
}
```

## OAuth discovery endpoints

| Metadata | URL |
| --- | --- |
| MCP endpoint | `https://mcp.bellyfed.com/mcp` |
| Protected Resource Metadata | `https://mcp.bellyfed.com/.well-known/oauth-protected-resource` |
| Authorization Server Metadata | `https://mcp.bellyfed.com/.well-known/oauth-authorization-server` |
| Dynamic Client Registration | `https://mcp.bellyfed.com/oauth/register` |
| Health readiness | `https://mcp.bellyfed.com/ready` |

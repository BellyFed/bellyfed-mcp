# Connect BellyFed to Other MCP Clients

BellyFed implements standard MCP Streamable HTTP with OAuth 2.1 (PKCE S256) and RFC 7591 Dynamic Client Registration.

## Standard MCP JSON (`.mcp.json`)

Works in Cursor, Antigravity, VS Code, Windsurf, and other hosts that support remote Streamable HTTP MCP servers:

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

## Stdio-only clients (`mcp-remote` bridge)

If your client only supports local stdio MCP servers or does not support remote OAuth yet, use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "bellyfed": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.bellyfed.com/mcp"]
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

# Connect BellyFed to OpenCode

OpenCode connects directly to BellyFed's remote Streamable HTTP MCP server using OAuth 2.1 and Dynamic Client Registration.

## OpenCode CLI

1. Add BellyFed to your global OpenCode configuration:

```bash
opencode mcp add --global --url https://mcp.bellyfed.com/mcp bellyfed
```

2. Authenticate with your BellyFed account:

```bash
opencode mcp auth bellyfed
```

3. Sign in on BellyFed, review the permissions, tick any required acknowledgment boxes, and select **Approve**.
4. Verify the connection:

```bash
opencode mcp list
```

## Config file (`~/.config/opencode/opencode.json`)

```json
{
  "mcp": {
    "servers": {
      "bellyfed": {
        "type": "remote",
        "url": "https://mcp.bellyfed.com/mcp"
      }
    }
  }
}
```

### Required: ask for trip access when you sign in

OpenCode asks only for the permission BellyFed names first, which is place search. Without the `scope` line below, every trip question fails with "Insufficient scope". Add the line before you run `opencode mcp auth bellyfed`. If OpenCode was already running when you edited the file, sign in with `opencode mcp auth --standalone bellyfed` so the new line is used.

```json
{
  "mcp": {
    "servers": {
      "bellyfed": {
        "type": "remote",
        "url": "https://mcp.bellyfed.com/mcp",
        "oauth": {
          "scope": "bellyfed.profile.read bellyfed.trips.read bellyfed.places.read bellyfed.wallet.read"
        }
      }
    }
  }
}
```

## Notes

- OpenCode's default OAuth callback (`http://127.0.0.1:19876/mcp/oauth/callback`) works natively with BellyFed.
- To sign out from OpenCode, run `opencode mcp logout bellyfed`, or revoke access at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

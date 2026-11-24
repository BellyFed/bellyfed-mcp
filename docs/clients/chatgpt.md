# Connect BellyFed to ChatGPT

Use BellyFed's hosted Streamable HTTP MCP server with OAuth.

## Setup in ChatGPT

1. Open **Settings → Apps & Connectors** in ChatGPT (enable Developer Mode if using a custom connector).
2. Choose **Create** (or **Add custom connector**) and enter:
   - **MCP Server URL:** `https://mcp.bellyfed.com/mcp`
   - **Authentication:** OAuth
3. Save the connector and click **Connect**.
4. Sign in to your BellyFed account on `app.bellyfed.com/connect-app`.
5. Review the requested permissions, tick any required acknowledgment checkboxes, and select **Approve**.
6. ChatGPT redirects back and refreshes the available BellyFed tools.

## Try it

- "Show my saved trips in BellyFed."
- "Summarize my upcoming trip in BellyFed and list what is still unchecked on the prep list."
- "Help me save this food photo as a private record in BellyFed."

## Notes

- ChatGPT handles native image attachments automatically for private food records (up to 8 MiB).
- Start a new chat if you recently updated permissions so ChatGPT loads the refreshed tool catalog.
- Manage or revoke access at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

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

- "Show my saved trips in BellyFed with links to open them."
- "Create a private BellyFed trip from this itinerary screenshot."
- "Add this travel photo to Day 1 of my BellyFed trip."
- "Make a framed BellyFed Trip Poster and Travel Book for my trip."
- "Help me save this food photo as a private record in BellyFed."

## Notes

- ChatGPT handles native image attachments automatically (up to 8 MiB) for itinerary screenshots (`draft_trip_plan`), private trip photos (`prepare_trip_photo`), Trip Poster artwork (`draft_trip_poster`), Travel Book artwork (`draft_travel_book`), and private food records (`prepare_private_vouch_photo`).
- When a reviewed action returns a BellyFed `reviewUrl`, open it on `app.bellyfed.com/review-action` to approve the exact draft once inside BellyFed before returning to ChatGPT to finish applying it.
- Start a new chat if you recently updated permissions so ChatGPT loads the refreshed tool catalog.
- Manage or revoke access at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

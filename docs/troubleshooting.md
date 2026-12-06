# Troubleshooting

## Account and sign-in

- **Account required:** You need an active BellyFed account before approving a connector. Joining the waitlist does not create an account.
- **Wrong account linked:** The approval screen shows the signed-in BellyFed account at the top. To link a different account, sign in to that account on BellyFed and restart the connection from your assistant.

## Local return address (OAuth callback)

BellyFed accepts:

- Any exact HTTPS callback URL (no wildcards, credentials, or fragments).
- Loopback HTTP callbacks on `http://127.0.0.1:<port>/...`, `http://[::1]:<port>/...`, and `http://localhost:<port>/...`.
- Fixed native callback example: `http://localhost:8787/callback`.

If a client fails during OAuth registration with `invalid_client_metadata`, verify that:

- `token_endpoint_auth_method` is `"none"` (public PKCE S256 client).
- `response_types` is `["code"]`.
- `redirect_uris` uses HTTPS or a valid loopback callback.

## Permissions and scopes

BellyFed offers these OAuth scopes:

- `bellyfed.profile.read` — read your display profile.
- `bellyfed.places.read` — search public places and dishes.
- `bellyfed.trips.read` — list trips with direct links, read summaries and prep lists, ask trip questions, and prepare Trip Poster or Travel Book briefs and status.
- `bellyfed.trips.write` — update prep lists and itinerary stops with Undo, and upload reviewed private trip photos.
- `bellyfed.trips.generate` — draft and generate new trips, Trip Posters, and Travel Books after confirmation.
- `bellyfed.wallet.read` — read trip spending summaries.
- `bellyfed.wallet.write` — add or undo reviewed trip expenses.
- `bellyfed.vouches.read` — read your private food records and photos.
- `bellyfed.vouches.private.write` — save, edit, attach a photo to, or undo private food records.

If a tool call fails with `insufficient_scope`, reconnect your assistant and approve the additional permission (or pass `--scopes` in Codex CLI).

## Disconnecting or resetting access

1. Open [Connected Apps](https://app.bellyfed.com/settings/connected-apps) in BellyFed.
2. Select **Disconnect**, then **Revoke access**.
3. Clear local credentials in your client (for example `opencode mcp logout bellyfed` or removing and re-adding the server in Claude Code / Codex) before reconnecting.

## Checking server readiness

```bash
curl -sS https://mcp.bellyfed.com/ready
```

Expected response:

```json
{"status":"ready"}
```

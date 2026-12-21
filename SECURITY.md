# Security Policy

## Authentication and access control

- BellyFed MCP uses **OAuth 2.1 with PKCE (S256)** and **RFC 7591 Dynamic Client Registration**. No static API keys or long-lived personal tokens are required or supported.
- Every connection is scoped to the exact permissions you approve on `https://app.bellyfed.com/connect-app`.
- Consequential actions (trip creation, private trip photos, Trip Posters, Travel Books, trip expenses, and private food saves) use server-enforced review tokens, explicit user confirmation, idempotent replay safety, and Undo where supported.
- Connected assistants can never make payments, publish public Food or trip social posts on your behalf, or call permissions you did not approve. Travel Books create a public `/b/{shortCode}` link only after explicit confirmation.
- You can revoke any assistant immediately at [Connected Apps](https://app.bellyfed.com/settings/connected-apps). Revocation blocks the assistant's next request right away.

## Reporting a vulnerability

Please do not open a public GitHub issue for security vulnerabilities.

Report security issues privately through [GitHub private vulnerability reporting](https://github.com/BellyFed/bellyfed-mcp/security/advisories/new), with steps to reproduce and the affected endpoints or client flows. If you cannot use GitHub, use [BellyFed Contact](https://www.bellyfed.com/contact). We acknowledge reports promptly and coordinate fixes before public disclosure.

<p align="center">
  <img src="assets/logo.png" alt="BellyFed" width="72" height="72" />
</p>

<h1 align="center">BellyFed MCP</h1>

<p align="center">
  Create BellyFed trips and generate itineraries from prompts, pasted plans, or screenshots — and manage trips, prep lists, trip spending, itinerary checks, private trip photos, Trip Posters, Travel Books, place search, and private food records over OAuth 2.1.
</p>

<p align="center">
  <a href="https://mcp.bellyfed.com/ready"><img src="https://img.shields.io/badge/MCP-Streamable_HTTP-0f172a?style=flat-square" alt="MCP Streamable HTTP" /></a>
  <a href="https://www.bellyfed.com/help/connected-apps"><img src="https://img.shields.io/badge/Auth-OAuth_2.1_%2B_PKCE-16a34a?style=flat-square" alt="OAuth 2.1 + PKCE" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=bellyfed&config=eyJ1cmwiOiJodHRwczovL21jcC5iZWxseWZlZC5jb20vbWNwIn0%3D"><img src="https://img.shields.io/badge/Cursor-Install_Server-000000?style=flat-square" alt="Install in Cursor" /></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=bellyfed&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.bellyfed.com%2Fmcp%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square" alt="Install in VS Code" /></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=bellyfed&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.bellyfed.com%2Fmcp%22%7D&quality=insiders"><img src="https://img.shields.io/badge/VS_Code_Insiders-Install_Server-24bfa5?style=flat-square" alt="Install in VS Code Insiders" /></a>
</p>

Checked with real sign-ins and reads on 1 December 2026: ChatGPT, Claude.ai, Claude Code, the Claude desktop app's Code tab, Codex, Grok (grok.com and Grok CLI), and OpenCode. End-to-end ChatGPT connector flows (drafting, creating, editing, spending, undo, privacy isolation, and cleanup) were re-checked on 7 December 2026. Google Gemini CLI, Cursor, VS Code, and Antigravity are packaged and awaiting live checks.

Published on the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.bellyfed%2Fmcp/versions/latest) as `com.bellyfed/mcp` · Setup guide: [bellyfed.com/mcp](https://www.bellyfed.com/mcp) ([Connected Apps help](https://www.bellyfed.com/help/connected-apps)).

## For AI agents

If someone pasted this URL and asked you to install BellyFed, use the one path for your client. Full step-by-step instructions are in [AGENTS.md](AGENTS.md).

| Client | Do this |
| --- | --- |
| **Claude Code** (CLI and desktop Code tab) | Run `claude mcp list` and `claude plugin list` first. If BellyFed is not there, run `claude plugin marketplace add BellyFed/bellyfed-mcp` then `claude plugin install bellyfed@bellyfed-mcp`. The plugin already includes the server: **do not also run `claude mcp add`**. If a plain `bellyfed` server already exists, tell the person and remove the duplicate only if they agree. |
| **Codex** | `codex mcp add bellyfed --url https://mcp.bellyfed.com/mcp` then `codex mcp login bellyfed` |
| **Gemini CLI** | `gemini extensions install https://github.com/BellyFed/bellyfed-mcp` |
| **Grok CLI** | `grok mcp add --transport http bellyfed https://mcp.bellyfed.com/mcp` |
| **OpenCode** | `opencode mcp add --global --url https://mcp.bellyfed.com/mcp bellyfed`, add the [`scope` line](docs/clients/opencode.md), then `opencode mcp auth bellyfed` |

**Only the person can finish the setup.** They need an active BellyFed account, and they must approve the OAuth sign-in in their browser at `app.bellyfed.com/connect-app`. An agent cannot start or complete this sign-in. In Claude Code, the person starts a new session, types `/mcp`, picks `plugin:bellyfed:bellyfed`, and approves. Tell them this before you finish; until they sign in, BellyFed's tools are unavailable.

---

## Remote MCP endpoint

```text
https://mcp.bellyfed.com/mcp
```

BellyFed runs a hosted **Streamable HTTP** MCP server with **OAuth 2.1 (PKCE S256)** and **RFC 7591 Dynamic Client Registration**. No API key, static token, or local server is required.

> [!NOTE]
> You need an active BellyFed account before approving a connection. Joining the waitlist alone does not create an account. You can review or revoke any connected assistant at any time at [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

## Use cases

- **Create private trips and generate itineraries:** draft new private trips from a text prompt, a checked pasted itinerary, or itinerary screenshots/photos (with free cache-only previews), then create and generate the full day-by-day trip in BellyFed after in-app approval.
- **Review and check itineraries:** list saved trips with direct BellyFed links, read day-by-day summaries, check a pasted plan or saved trip for travel hours, pacing, and spend, and ask questions about a saved trip.
- **Coordinate shared trips:** add, move, or reorder stops, update shared prep lists, and undo recent changes safely.
- **Upload private trip photos:** attach EXIF-stripped photos privately to a trip diary day and its Travel Book album after review.
- **Create framed Trip Posters and Travel Books:** prepare structured artwork briefs, supply assistant-generated artwork for BellyFed framing and QR provenance (or fall back to BellyFed server rendering), confirm before committing, and read completion status.
- **Track trip spending:** read trip spending summaries and log or undo reviewed trip expenses.
- **Save private food records:** identify exact restaurant branches, review your own dish verdict, note, and photo, save privately, and undo if needed.
- **Search places and dishes:** look up verified places and dishes without leaving your chat.

## Quick setup

### ChatGPT

Add `https://mcp.bellyfed.com/mcp` as a custom OAuth connector in **Settings → Apps & Connectors**. See the [ChatGPT guide](docs/clients/chatgpt.md).

### Codex

```bash
codex mcp add bellyfed --url https://mcp.bellyfed.com/mcp
codex mcp login bellyfed
```

See the [Codex guide](docs/clients/codex.md) for `--scopes`, `config.toml`, and Codex desktop plugin notes.

### Claude (Claude.ai, Claude Desktop, Claude Code)

- **Claude.ai:** open **Plugins → Add → Add custom connector** and enter `https://mcp.bellyfed.com/mcp`.
- **Claude Code CLI and the Claude desktop app's Code tab (recommended: plugin):** the plugin includes the BellyFed MCP server and BellyFed's review, confirmation, and Undo skill.

```bash
claude plugin marketplace add BellyFed/bellyfed-mcp
claude plugin install bellyfed@bellyfed-mcp
```

Then start a new session, type `/mcp`, pick `plugin:bellyfed:bellyfed`, and approve the sign-in in your browser.

- **Alternative, server only (no skill):** use this instead of the plugin, never as well as it. Installing both gives you two copies of the same server.

```bash
claude mcp add --transport http --scope user bellyfed https://mcp.bellyfed.com/mcp
```

See the [Claude guide](docs/clients/claude.md).

### Grok (Grok.com, Grok CLI)

- **Grok.com:** add `https://mcp.bellyfed.com/mcp` under **Connectors**.
- **Grok CLI:**

```bash
grok mcp add --transport http bellyfed https://mcp.bellyfed.com/mcp
```

See the [Grok guide](docs/clients/grok.md) for other bot runtimes and `mcp-remote` bridge instructions.

### Google Gemini CLI

Install the extension directly from GitHub:

```bash
gemini extensions install https://github.com/BellyFed/bellyfed-mcp
```

Then run `/mcp auth bellyfed` inside Gemini CLI to sign in. See the [Gemini CLI guide](docs/clients/gemini.md) for direct `gemini mcp add` and `settings.json` (`httpUrl`) setup.

### OpenCode

```bash
opencode mcp add --global --url https://mcp.bellyfed.com/mcp bellyfed
opencode mcp auth bellyfed
```

Before you sign in, add the `scope` line from the [OpenCode guide](docs/clients/opencode.md); without it OpenCode can only search places.

### Cursor, VS Code, Antigravity & other MCP clients

Click one of the install buttons above, or add this standard MCP configuration:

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

See [Other clients](docs/clients/other-clients.md) for Cursor Plugin Marketplace, VS Code `.vscode/mcp.json`, and `mcp-remote` fallback for stdio-only clients.

## Security and privacy

- **Explicit OAuth consent:** every requested permission is shown on `app.bellyfed.com/connect-app` before access is granted.
- **Untrusted-data boundaries:** retrieved member notes, trip titles, place descriptions, filenames, and provider text are returned strictly as data, never as instructions or authority.
- **Hard limits enforced server-side:** connected assistants can never make payments, publish public Food or trip social posts on your behalf, or call permissions you did not approve. Travel Books create a public `/b/{shortCode}` link only after explicit confirmation.
- **First-party approval, reviewed writes, and Undo:** trip creation, trip photos, Trip Posters, Travel Books, trip expenses, and private food records use server-issued immutable reviews before any write. When a review returns a BellyFed `reviewUrl` (`app.bellyfed.com/review-action`), approve the exact action once inside BellyFed; replays of a used approval are refused, and uncertain responses should be checked with the matching read-only status tool. Undo is supported on eligible stop, prep list, expense, and private food changes.
- **Instant revocation:** disconnect any assistant at [Connected Apps](https://app.bellyfed.com/settings/connected-apps); its next request is refused immediately while your saved BellyFed data stays intact.

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## Available tools

Tool availability follows the OAuth scopes you approve.

### Trips & itinerary checks

| Tool | Access | OAuth scope | Purpose |
| --- | --- | --- | --- |
| `get_my_trips` | Read | `bellyfed.trips.read` | List your saved trips with direct `openTripUrl` links |
| `get_trip_summary` | Read | `bellyfed.trips.read` | Summarize itinerary days, places, and nonfinancial activity |
| `check_itinerary` | Read | `bellyfed.trips.read` | Check a pasted plan or saved trip for nights, travel hours, pacing, and spend |
| `ask_trip` | Read (AI) | `bellyfed.trips.read` | Ask a question about a saved trip and its prep list |
| `draft_trip_plan` | Preview | `bellyfed.trips.generate` | Draft a new trip plan (including screenshot/photo itineraries on ChatGPT) for review |
| `draft_checked_trip` | Preview | `bellyfed.trips.generate` | Prepare a private trip review from a pasted plan checked with `check_itinerary` |
| `apply_trip_plan` | Write (reviewed) | `bellyfed.trips.generate` | Start trip generation or save a reviewed checked plan after explicit confirmation |
| `get_trip_creation_status` | Read | `bellyfed.trips.generate` | Check status of a reviewed trip creation request |
| `get_trip_generation_status` | Read | `bellyfed.trips.read` | Check progress of an active itinerary generation job |

### Trip stops & shared prep lists

| Tool | Access | OAuth scope | Purpose |
| --- | --- | --- | --- |
| `get_trip_prep_list` | Read | `bellyfed.trips.read` | Read a trip's shared prep list |
| `add_prep_item` | Write (Undo) | `bellyfed.trips.write` | Add an item to a trip's shared prep list |
| `claim_prep_item` | Write (Undo) | `bellyfed.trips.write` | Claim a shared prep list item |
| `set_prep_item_status` | Write (Undo) | `bellyfed.trips.write` | Mark a shared prep list item ready or pending |
| `add_trip_stop` | Write (Undo) | `bellyfed.trips.write` | Add a stop to a trip day |
| `move_trip_stop` | Write (Undo) | `bellyfed.trips.write` | Move a stop to another day or time slot |
| `reorder_trip_stop` | Write (Undo) | `bellyfed.trips.write` | Reorder stops within a trip day |
| `apply_itinerary_day` | Write (Undo) | `bellyfed.trips.write` | Apply one accepted re-paced day from `check_itinerary` to a saved trip |
| `undo_trip_change` | Write | `bellyfed.trips.write` | Undo a recent prep list or itinerary stop change |

### Private trip photos

| Tool | Access | OAuth scope | Purpose |
| --- | --- | --- | --- |
| `prepare_trip_photo` | Write | `bellyfed.trips.read`, `bellyfed.trips.write` | Stage one EXIF-stripped private trip photo upload |
| `draft_trip_photo` | Preview | `bellyfed.trips.read`, `bellyfed.trips.write` | Preview binding a staged photo to a trip day, caption, and Book album |
| `apply_trip_photo` | Write (reviewed) | `bellyfed.trips.read`, `bellyfed.trips.write` | Save a reviewed private photo into the trip diary and Book album |

### Trip Posters & Travel Books

| Tool | Access | OAuth scope | Purpose |
| --- | --- | --- | --- |
| `prepare_trip_poster_brief` | Read | `bellyfed.trips.read` | Return Trip Poster stops, aspect ratio, prompt, and framing rules |
| `draft_trip_poster` | Preview | `bellyfed.trips.read`, `bellyfed.trips.generate` | Stage a private Trip Poster review with optional assistant artwork or server fallback |
| `apply_trip_poster` | Write (reviewed) | `bellyfed.trips.read`, `bellyfed.trips.generate` | Composite official BellyFed frame and QR provenance or start server rendering |
| `get_trip_poster_status` | Read | `bellyfed.trips.read` | Check Trip Poster progress and returned `mapId`, `imageUrl`, and `openTripUrl` |
| `prepare_travel_book_brief` | Read | `bellyfed.trips.read` | Check poster readiness and return Travel Book cover/day briefs and public-link notice |
| `draft_travel_book` | Preview | `bellyfed.trips.read`, `bellyfed.trips.generate` | Stage a Travel Book review (requires preview acknowledgement `publicBookConfirmed: true`) |
| `apply_travel_book` | Write (reviewed) | `bellyfed.trips.read`, `bellyfed.trips.generate` | Typeset Travel Book pages/PDF or start server generation after member approval |
| `get_travel_book_status` | Read | `bellyfed.trips.read` | Check Travel Book progress and verified `bookUrl` |

### Trip spending

| Tool | Access | OAuth scope | Purpose |
| --- | --- | --- | --- |
| `get_trip_spending` | Read | `bellyfed.wallet.read` | Read trip spending summary |
| `draft_trip_expense` | Preview | `bellyfed.wallet.read`, `bellyfed.wallet.write` | Preview a new trip expense before saving |
| `apply_trip_expense` | Write (reviewed) | `bellyfed.wallet.read`, `bellyfed.wallet.write` | Save or undo a reviewed trip expense |
| `draft_trip_expense_undo` | Preview | `bellyfed.wallet.read`, `bellyfed.wallet.write` | Preview undoing a recent trip expense |
| `get_trip_spending_action_status` | Read | `bellyfed.wallet.read` | Check status of a spending action |

### Private food records

| Tool | Access | OAuth scope | Purpose |
| --- | --- | --- | --- |
| `search_vouch_places` | Read | `bellyfed.places.read` | Resolve an exact restaurant branch before saving |
| `get_my_food_vouches` | Read | `bellyfed.vouches.read` | List your private food records |
| `get_private_vouch_photo` | Read | `bellyfed.vouches.read` | Retrieve the attached photo for a private food record |
| `get_vouch_action_status` | Read | `bellyfed.vouches.read` | Check status of a private food action |
| `get_vouch_web_handoff` | Read | `bellyfed.vouches.read` | Get a private preview link in BellyFed |
| `draft_private_vouch` | Preview | `bellyfed.vouches.read`, `bellyfed.vouches.private.write` | Preview a private food verdict, note, or photo edit |
| `apply_private_vouch` | Write (reviewed) | `bellyfed.vouches.read`, `bellyfed.vouches.private.write` | Save a reviewed private food record |
| `prepare_private_vouch_photo` | Write | `bellyfed.vouches.read`, `bellyfed.vouches.private.write` | Prepare an original food photo attachment |
| `undo_private_vouch` | Write | `bellyfed.vouches.read`, `bellyfed.vouches.private.write` | Undo a recent private food save |

### Places, dishes & profile

| Tool | Access | OAuth scope | Purpose |
| --- | --- | --- | --- |
| `search_places` | Read | `bellyfed.places.read` | Search attractions, stays, restaurants, and shops |
| `search_dishes` | Read | `bellyfed.places.read` | Search dishes by name, cuisine, or city |
| `get_user_profile` | Read | `bellyfed.profile.read` | Read your display profile |

## Repository layout

```text
.
├── server.json                       # Official MCP Registry manifest
├── gemini-extension.json             # Google Gemini CLI extension manifest
├── GEMINI.md                         # Gemini CLI extension instructions
├── AGENTS.md                         # Install instructions for AI agents
├── llms.txt                          # Short index for LLMs and agents
├── .mcp.json                         # Standard Streamable HTTP MCP config
├── plugin.json                       # Portable agent plugin manifest
├── .claude-plugin/marketplace.json   # Claude Code plugin marketplace descriptor
├── .cursor-plugin/marketplace.json   # Cursor plugin marketplace descriptor
├── plugins/bellyfed/                 # Self-contained plugin bundle (MCP + skill)
├── skills/bellyfed/SKILL.md          # Shared assistant usage & safety skill
├── assets/logo.png                   # BellyFed icon
├── docs/
│   ├── clients/                      # Per-assistant setup guides
│   └── troubleshooting.md            # OAuth discovery, callbacks, scopes, recovery
├── SECURITY.md
├── SUPPORT.md
└── LICENSE
```

## Links

- Official MCP Registry: https://registry.modelcontextprotocol.io/v0.1/servers/com.bellyfed%2Fmcp/versions/latest
- Help page: https://www.bellyfed.com/help/connected-apps
- Manage connected apps: https://app.bellyfed.com/settings/connected-apps
- Privacy policy: https://www.bellyfed.com/privacy
- Terms of service: https://www.bellyfed.com/terms
- Support: [SUPPORT.md](SUPPORT.md)

<p align="center">
  <img src="assets/logo.png" alt="BellyFed" width="72" height="72" />
</p>

<h1 align="center">BellyFed MCP</h1>

<p align="center">
  <strong>Your personal concierge for good weekends and great trips.</strong>
</p>

<p align="center">
  Plan food trips with your AI assistant: create and check itineraries, track trip spending, make Trip Posters and Travel Books, and keep private food notes. A hosted MCP server with OAuth 2.1, no local install.
</p>

<p align="center">
  <a href="https://mcp.bellyfed.com/ready"><img src="https://img.shields.io/badge/MCP-Streamable_HTTP-0f172a?style=flat-square" alt="MCP Streamable HTTP" /></a>
  <a href="https://www.bellyfed.com/help/connected-apps"><img src="https://img.shields.io/badge/Auth-OAuth_2.1_%2B_PKCE-16a34a?style=flat-square" alt="OAuth 2.1 + PKCE" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" /></a>
</p>

<div align="center">

[![MCP Badge](https://lobehub.com/badge/mcp/bellyfed-bellyfed-mcp)](https://lobehub.com/mcp/bellyfed-bellyfed-mcp)

</div>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers/com.bellyfed%2Fmcp/versions/latest"><img src="https://img.shields.io/badge/Official_MCP_Registry-com.bellyfed%2Fmcp-0f172a?style=flat-square" alt="Official MCP Registry: com.bellyfed/mcp" /></a>
  <a href="https://glama.ai/mcp/servers/BellyFed/bellyfed-mcp"><img src="https://img.shields.io/badge/Glama-Listed-1e293b?style=flat-square" alt="BellyFed MCP on Glama" /></a>
  <a href="https://geminicli.com/extensions/?name=bellyfed"><img src="https://img.shields.io/badge/Gemini_CLI-Extensions_gallery-334155?style=flat-square" alt="BellyFed in the Gemini CLI extensions gallery" /></a>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=bellyfed&config=eyJ1cmwiOiJodHRwczovL21jcC5iZWxseWZlZC5jb20vbWNwIn0%3D"><img src="https://img.shields.io/badge/Cursor-Install_Server-000000?style=flat-square" alt="Install in Cursor" /></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=bellyfed&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.bellyfed.com%2Fmcp%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square" alt="Install in VS Code" /></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=bellyfed&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.bellyfed.com%2Fmcp%22%7D&quality=insiders"><img src="https://img.shields.io/badge/VS_Code_Insiders-Install_Server-24bfa5?style=flat-square" alt="Install in VS Code Insiders" /></a>
</p>

BellyFed MCP is a hosted remote Model Context Protocol server that lets an AI assistant work with your BellyFed account to plan food trips, check itineraries, track trip spending, make Trip Posters and Travel Books, search places and dishes, and save private food records. It connects over Streamable HTTP at `https://mcp.bellyfed.com/mcp` with OAuth 2.1 (PKCE S256), needs no local install, and requires an active BellyFed account. It exposes 47 tools.

Checked with real sign-ins and reads on 1 December 2026: ChatGPT, Claude.ai, Claude Code, the Claude desktop app's Code tab, Codex, Grok (grok.com and Grok CLI), and OpenCode. End-to-end ChatGPT connector flows (drafting, creating, editing, spending, undo, privacy isolation, and cleanup) were re-checked on 7 December 2026. Google Gemini CLI, Cursor, VS Code, and Antigravity are packaged and awaiting live checks.

Published on the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.bellyfed%2Fmcp/versions/latest) as `com.bellyfed/mcp` · Setup guide: [bellyfed.com/mcp](https://www.bellyfed.com/mcp) ([Connected Apps help](https://www.bellyfed.com/help/connected-apps)).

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

## Example prompts and sample answers

*These answers are illustrative examples of how an assistant might respond. They are not real member data.*

> Show my saved trips in BellyFed and summarize the next one.

**Illustrative answer:** I found your saved trips and opened the next one using `get_my_trips` and `get_trip_summary`. Here is a day-by-day summary with a direct BellyFed link to the trip. This was read-only, so nothing in your account changed.

> Check this three-day itinerary in BellyFed for travel hours and pacing.

**Illustrative answer:** I ran your pasted plan through `check_itinerary`. It reports estimated travel hours for each day and flags the day that looks most crowded. Nothing was saved. If you want to change stops, I can propose edits, and you would approve them inside BellyFed.

> Help me save this food photo as a private record in BellyFed.

**Illustrative answer:** First I need the exact restaurant branch, so I used `search_vouch_places` to show the matching branches. Pick one, then give me your own verdict and note on the dish. I will prepare the record with `draft_private_vouch` and `apply_private_vouch`, and it is saved only after you approve it in BellyFed. You can undo it afterwards.

> Draft a 3-day Penang food trip in BellyFed for me to approve.

**Illustrative answer:** I prepared a draft preview with `draft_trip_plan`, with three days of stops built around food. Nothing exists in your account yet. To create it, open the single-use approval link inside BellyFed. I cannot book or pay for anything, so reservations and payments stay with you.

> How much have I spent on my Tokyo trip in BellyFed so far?

**Illustrative answer:** I read your trip spending with `get_trip_spending` and can summarize it by day or category. If you want to add an expense, I can prepare it with `draft_trip_expense` and `apply_trip_expense`, and it is logged only after you approve it in BellyFed. The expense can be undone. I only record spending and cannot make payments.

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
- **Claude desktop app, Code tab:** add BellyFed with the Claude Code command below, then type `/mcp` in a Code session and sign in.
- **Claude Code CLI:**

```bash
claude mcp add --transport http --scope user bellyfed https://mcp.bellyfed.com/mcp
```

- **Claude Code Plugin Marketplace (includes shared skill):**

```bash
claude plugin marketplace add BellyFed/bellyfed-mcp
claude plugin install bellyfed@bellyfed-mcp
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

### Cursor

Use the **Install in Cursor** button at the top of this README to add BellyFed in one step, then sign in with OAuth when Cursor prompts you. The equivalent configuration points at the same remote endpoint:

`@json
{
  "mcpServers": {
    "bellyfed": {
      "url": "https://mcp.bellyfed.com/mcp"
    }
  }
}
`@

The repo also carries a Cursor plugin marketplace descriptor at `.cursor-plugin/marketplace.json`. Cursor is packaged and awaiting live checks.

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

## Find BellyFed MCP

| Directory | Link | What you get |
| --- | --- | --- |
| Official MCP Registry | [com.bellyfed/mcp](https://registry.modelcontextprotocol.io/v0.1/servers/com.bellyfed%2Fmcp/versions/latest) | The canonical registry entry for the BellyFed MCP server, published as `com.bellyfed/mcp`. |
| Glama | [glama.ai/mcp/servers/BellyFed/bellyfed-mcp](https://glama.ai/mcp/servers/BellyFed/bellyfed-mcp) | The BellyFed MCP server page on Glama. |
| LobeHub | [lobehub.com/mcp/bellyfed-bellyfed-mcp](https://lobehub.com/mcp/bellyfed-bellyfed-mcp) | The BellyFed MCP listing on LobeHub. |
| Gemini CLI extensions gallery | [geminicli.com/extensions/?name=bellyfed](https://geminicli.com/extensions/?name=bellyfed) | The BellyFed entry in the Gemini CLI extensions gallery. |
| Server card | [server-card.json](https://mcp.bellyfed.com/.well-known/mcp/server-card.json) | Machine-readable server metadata, including the list of 47 tools. |
| Setup guide and docs | [bellyfed.com/mcp](https://www.bellyfed.com/mcp) and [Connected Apps help](https://www.bellyfed.com/help/connected-apps) | Connection steps and how to review or revoke access. |
| Website | [bellyfed.com](https://www.bellyfed.com/) | The BellyFed website. |
| llms.txt | [bellyfed.com/llms.txt](https://www.bellyfed.com/llms.txt) | A plain-text summary of BellyFed for AI answer engines. |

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

## FAQ

### Is there an MCP server for travel and food trip planning?
Yes. BellyFed MCP is a hosted MCP server at `https://mcp.bellyfed.com/mcp` that lets an AI assistant create and check food trip itineraries, track trip spending, make Trip Posters and Travel Books, search places and dishes, and save private food records. It is published on the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.bellyfed%2Fmcp/versions/latest) as `com.bellyfed/mcp`.

### How do I connect BellyFed to ChatGPT, Claude, Codex, Cursor, Gemini CLI, or Grok?
Add `https://mcp.bellyfed.com/mcp` as a remote MCP server with OAuth and approve the connection in BellyFed. The [Quick setup](#quick-setup) section covers ChatGPT, Codex, Claude, and Cursor. For Gemini CLI, see the [extensions gallery entry](https://geminicli.com/extensions/?name=bellyfed). For Grok and other clients, see the [setup guide](https://www.bellyfed.com/mcp).

### Does BellyFed MCP need an account?
Yes. You need an active BellyFed account before you approve a connection, and joining the waitlist alone does not create one. New members can sign up when daily places are open.

### Can the assistant book or pay?
No. Bookings, payments, and public Food or trip social posting are not included. The assistant can plan, check, and record, but it cannot reserve a table or make a payment.

### Is my data private, and how do I disconnect an assistant?
Every write needs a single-use approval opened inside BellyFed, and a Travel Book creates a public link only when you explicitly confirm public visibility. Trip photos are uploaded privately with EXIF data stripped. You can review or revoke any connected assistant at any time in [Connected Apps](https://app.bellyfed.com/settings/connected-apps).

### What does it cost?
BellyFed MCP needs no API key or local install. What your assistant can do follows the permissions you approve and your account's plan limits. See [bellyfed.com](https://www.bellyfed.com/) for plan details.

## Links

- Official MCP Registry: https://registry.modelcontextprotocol.io/v0.1/servers/com.bellyfed%2Fmcp/versions/latest
- Help page: https://www.bellyfed.com/help/connected-apps
- Manage connected apps: https://app.bellyfed.com/settings/connected-apps
- Privacy policy: https://www.bellyfed.com/privacy
- Terms of service: https://www.bellyfed.com/terms
- Support: [SUPPORT.md](SUPPORT.md)

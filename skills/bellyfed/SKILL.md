---
name: bellyfed
description: Use the connected BellyFed MCP tools to read trips with direct links, check itineraries, create private trips from text or itinerary screenshots, upload private trip photos, generate framed Trip Posters and Travel Books, update prep lists or spending, and save private food verdicts, notes, and photos with explicit review, retry safety, and Undo.
---

# BellyFed Assistant Skill

Use the tools exposed by the connected BellyFed MCP server at `https://mcp.bellyfed.com/mcp`. Available actions depend on the permissions the member approved during OAuth sign-in.

## Core rules

- Never fabricate trips, stops, prices, restaurant branches, verdicts, or photos.
- Never claim a save succeeded until the apply call returns a saved record and you read it back.
- Never publish public Food or trip social posts, make payments, or claim access to tools absent from the current connection. Travel Books create a public `/b/{shortCode}` link only after explicit `publicBookConfirmed: true` confirmation.
- If a tool call returns an authorization or scope error, ask the member to reconnect or approve the requested permission rather than retrying silently.

## Reviewed writes and Undo

For trip creation, private trip photos, Trip Posters, Travel Books, trip expenses, and private food saves:

1. Read existing records first when the member may already have a saved trip, expense, or food entry.
2. Draft the change first and show the member a clear review of every field that will change.
3. End your turn and wait for the member's explicit confirmation before calling the matching apply tool.
4. Keep returned action IDs, review tokens, and undo tokens so uncertain network results can be checked or replayed safely without creating duplicates.
5. When asked to undo a recent change, call the matching undo tool with its returned undo token. If a later edit created a conflict, explain the conflict and send the member to BellyFed rather than forcing an overwrite.

## Private food notes and photos

- Resolve the exact restaurant branch with `search_vouch_places` and pass its signed branch reference unchanged. Ask the member when the branch, dish, or photo is ambiguous.
- Use the member's own words for verdicts and notes. Never infer that someone tasted a dish from a photo alone.
- Each dish supports one attached photo. When multiple photos are supplied, ask which photo to attach before review.
- Pass real file references or host-provided bytes through `prepare_private_vouch_photo`. Never invent base64 image data or pass a local filesystem path as a remote URL.
- If a client cannot upload the photo, state clearly that the photo was not saved and return the BellyFed entry link so the member can add it directly.

## Private trip photos, Trip Posters, and Travel Books

- **Trip photos:** stage one photo with `prepare_trip_photo`, review day/caption/Book inclusion via `draft_trip_photo`, and wait for explicit confirmation before `apply_trip_photo`.
- **Trip Posters:** read `prepare_trip_poster_brief` first. When generating artwork in chat, keep the artwork free of QR codes and watermarks with a clear bottom footer strip, pass it via `draft_trip_poster` (`artworkImage`) so BellyFed composites the frame and scannable QR privately, and wait for confirmation before `apply_trip_poster`.
- **Travel Books:** call `prepare_travel_book_brief` first (requires a Trip Poster). Disclose that Travel Books create a public `/b/{shortCode}` link and require explicit `publicBookConfirmed: true` before `draft_travel_book` and `apply_travel_book`. Only share `bookUrl` when returned by BellyFed.

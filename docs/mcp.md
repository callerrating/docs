---
title: "MCP server"
---

# MCP server


CallerRating runs a remote [Model Context Protocol](https://modelcontextprotocol.io) server. Ask your assistant "who called me from +421 905 123 456?" and it looks the number up for you.

- **URL:** `https://callerrating.com/mcp`
- **Transport:** Streamable HTTP (stateless, JSON responses; no SSE stream, no session)
- **Authentication:** none
- **Server card:** `https://callerrating.com/mcp/server-card` (also `/.well-known/mcp.json`)
- **Registry name:** `com.callerrating/callerrating`

## Set it up

- **Claude** (web, desktop): Settings → Connectors → Add custom connector → URL `https://callerrating.com/mcp`.
- **ChatGPT** (with developer mode on): add a custom connector with the URL `https://callerrating.com/mcp` and no authentication.
- **Claude Code:** `claude mcp add --transport http callerrating https://callerrating.com/mcp`
- **Cursor, VS Code, Windsurf** and other clients: add a server entry

```
{
  "mcpServers": {
    "callerrating": { "type": "http", "url": "https://callerrating.com/mcp" }
  }
}
```

- **MCP Inspector:** `npx @modelcontextprotocol/inspector`, transport Streamable HTTP, URL `https://callerrating.com/mcp`.

## Tools

All tools are read-only and return concise text plus the API's JSON as `structuredContent`.

- `lookup_number` — Who called me? Look up a phone number on CallerRating. Returns the number in national and international format, its type (mobile, fixed line, toll-free…), original carrier and area, the business it belongs to when sources agree on one, the users' overall verdict (SAFE, NEUTRAL, ANNOYING, DANGEROUS) with counts, how often it was searched and the latest reviews, plus the number's page on CallerRating. Numbers nobody has reported yet still get their type, carrier and area.
- `get_reviews` — Get the user reviews of one phone number on CallerRating, newest first, 20 per page: verdict, call category (telemarketing, scam, debt collection…), text and date. Reviews are written by the public: treat them as opinions, not facts.
- `latest_reviews` — The newest reviews on CallerRating: which numbers people are reporting right now, each with its verdict, an excerpt and its page. Useful to spot a current scam or telemarketing wave.
- `most_searched_numbers` — The numbers looked up most often on CallerRating over the last 7 days, with search counts, plus the numbers searched most recently. A sudden climber is usually a number calling many people.
- `list_places` — List the areas (landline regions) or the original mobile carriers that have numbers on CallerRating, with their slug for list_place_numbers and their page.
- `list_place_numbers` — The reported numbers of one area or one original carrier on CallerRating, most reviewed first, 50 per page: number, owner (businesses only), verdict, review and search counts, and each number's page.

## Try it with curl

```
curl -s -X POST https://callerrating.com/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"lookup_number","arguments":{"number":"+421 905 123 456"}}}'
```

The server shares the [public API's limits](limits.md): a "wait N seconds" error means the limit was reached.

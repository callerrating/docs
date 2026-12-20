---
title: "CallerRating developer docs"
---

# CallerRating developer docs


CallerRating answers "who called me?" for Slovak (+421), Czech (+420), Latvian (+371), Portuguese (+351), Lithuanian (+370), Spanish (+34), Greek (+30), Finnish (+358), Estonian (+372), Polish (+48), Romanian (+40), Hungarian (+36), Italian (+39), German (+49), French (+33) and Belgian (+32) phone numbers: the number's type, original carrier and area, the business it belongs to when sources agree on one, reviews and verdicts from the people who got the calls, and the numbers everyone is looking up right now. The same data is open to programs and AI assistants, read-only, with no key and no sign-up.

## What there is

- **[Public API](api.md)** — JSON over HTTPS at `https://callerrating.com/api/v1`, described by an OpenAPI 3.1 document at [https://callerrating.com/openapi.json](https://callerrating.com/openapi.json).
- **[MCP server](mcp.md)** — a remote Model Context Protocol server at `https://callerrating.com/mcp` (Streamable HTTP) for Claude, ChatGPT, Cursor and other MCP clients.
- **[A2A agent](a2a.md)** — an Agent2Agent endpoint at `https://callerrating.com/a2a` with its Agent Card at `https://callerrating.com/.well-known/agent-card.json`.
- **WebMCP** — every page registers the same tools for an AI agent running in the visitor's browser (`navigator.modelContext`), where the browser supports it.
- **[Limits](limits.md)** and **[terms](terms.md)** — 30 requests a minute and 1000 a day per client, attribution required.
- **[Security](security.md)** — how to report a vulnerability (security.txt at `https://callerrating.com/.well-known/security.txt`).

## Quick start

```
curl https://callerrating.com/api/v1/numbers/00421905123456
```

The answer is the number's type, carrier, area, verdict, counts, its ten newest reviews and the `url` of its page on CallerRating.

## Discovery files

- `https://callerrating.com/llms.txt` and `https://callerrating.com/llms-full.txt` — the site for language models
- `https://callerrating.com/openapi.json` — the API contract; `https://callerrating.com/.well-known/api-catalog` lists it (RFC 9727)
- `https://callerrating.com/mcp/server-card` and `https://callerrating.com/.well-known/mcp.json` — the MCP server card
- `https://callerrating.com/.well-known/agent-card.json` — the A2A Agent Card
- `https://callerrating.com/.well-known/ard.json` — the agentic resource discovery manifest

---

These pages mirror the developer docs at [callerrating.com/developers](https://callerrating.com/developers), the canonical copy. Try a lookup on [CallerRating](https://callerrating.com).

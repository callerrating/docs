---
title: "A2A agent"
---

# A2A agent


Other AI agents can ask CallerRating through the [Agent2Agent protocol](https://a2a-protocol.org).

- **Agent Card:** `https://callerrating.com/.well-known/agent-card.json` (also `/.well-known/agent.json`)
- **Endpoint:** `https://callerrating.com/a2a`, JSON-RPC binding, A2A 1.0 (`A2A-Version: 1.0`) and 0.3 (no header)
- **Authentication:** none; no streaming, no push notifications, no tasks: every `message/send` (`SendMessage`) gets one Message back

## Asking

Plain text works: a phone number anywhere in the text is looked up, "latest reviews" and "most searched numbers" return the feed. For exact control send a data part `{"skill": "<tool>", "arguments": {…}}` with one of the [MCP tools](mcp.md#tools); the Agent Card lists each skill with its JSON Schema.

```
curl -s -X POST https://callerrating.com/a2a -H 'Content-Type: application/json' -d '{
  "jsonrpc": "2.0", "id": 1, "method": "message/send",
  "params": {"message": {"kind": "message", "messageId": "1", "role": "user",
    "parts": [{"kind": "text", "text": "Who called me from +421 905 123 456?"}]}}
}'
```

The reply has a text part for people and a data part with the API's JSON. Limits are the [public API's](limits.md).

---
title: "Limits"
---

# Limits


The public API, the MCP server and the A2A agent share one allowance per client IP address:

- **30 requests per minute**
- **1000 requests per day** (rolling from the first request)

Over the limit the API answers `429` with `Retry-After` (seconds) and the MCP and A2A tools answer "wait N seconds". Wait, then continue; don't spread calls over many addresses to get around the limit.

Pages are capped as well: 50 reviews per page and 21 pages, 20 entries per feed list, 50 numbers per area or carrier page and 21 pages.

Need more for a legitimate project (research, a spam filter, a newsroom)? Write to info@callerrating.com with what you are building.

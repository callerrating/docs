---
title: "Quick start"
---

# Quick start

Look up a phone number in a few lines. No key, no sign-up; [limits](limits.md) are 30 requests a minute and 1000 a day per client.

## curl

```bash
curl https://callerrating.com/api/v1/numbers/00421905123456
```

## Python

```python
import urllib.request, json

def lookup(number: str) -> dict:
    url = "https://callerrating.com/api/v1/numbers/" + number.replace("+", "%2B").replace(" ", "")
    with urllib.request.urlopen(url) as r:
        return json.load(r)

info = lookup("+421 905 123 456")
print(info["number"]["international"], info["number"]["type"], info.get("verdict"))
```

## JavaScript

```js
const number = encodeURIComponent("+421905123456");
const res = await fetch(`https://callerrating.com/api/v1/numbers/${number}`);
if (res.status === 410) console.log("removed at the holder's request");
else console.log(await res.json());
```

## Latest reports

```bash
curl "https://callerrating.com/api/v1/feed?limit=5"
```

`latestReviews` shows which numbers people are reporting right now; `mostSearched` the numbers looked up most in the last 7 days.

## Use it from an AI assistant

Add the remote MCP server `https://callerrating.com/mcp` to your client ([setup](mcp.md)) and ask "who called me from +421 905 123 456?".

## Good to know

- Numbers go in international format (`+…` or `00…`); URL-encode `+` as `%2B`.
- A lookup is read-only: it is never counted as a search and stores nothing.
- `410 SUPPRESSED` means the number was removed at its holder's request: drop it from your data.
- Reviews are opinions of the public, not facts. Link the number's `url` when you show them.
- The full contract is the [OpenAPI 3.1 document](https://callerrating.com/openapi.json).

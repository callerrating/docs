---
title: "Public API"
---

# Public API


Base URL: `https://callerrating.com/api/v1`. Read-only JSON over HTTPS, CORS open to every origin, no key. OpenAPI 3.1: [https://callerrating.com/openapi.json](https://callerrating.com/openapi.json). One API for every covered country: Slovak (+421), Czech (+420), Latvian (+371), Portuguese (+351), Lithuanian (+370), Spanish (+34), Greek (+30), Finnish (+358), Estonian (+372), Polish (+48), Romanian (+40), Hungarian (+36), Italian (+39), German (+49), French (+33) and Belgian (+32) numbers, in international format (`+…` or `00…`). The feed merges all countries; area and carrier lists take `?country=` (SK, CZ, LV, PT, LT, ES, GR, FI, EE, PL, RO, HU, IT, DE, FR, BE). Each answer links the number's page on its country's site.

## Endpoints

- `GET /numbers/{number}` — one number: `number` (E.164, national and international format, type, original carrier, area), `known`, `owner` (a business or organisation, never a private person), `verdict` (SAFE, NEUTRAL, ANNOYING or DANGEROUS), `stats` (review counts per verdict, searches), the ten newest `reviews` and the page `url`. A lookup is not counted as a search and stores nothing.
- `GET /numbers/{number}/reviews?page=0&size=20` — reviews newest first, up to 50 per page and 21 pages.
- `GET /feed?limit=10` — `latestReviews`, `mostSearched` (last 7 days, with counts) and `recentlySearched`, up to 20 each.
- `GET /areas` and `GET /areas/{slug}?page=0` — landline areas that have numbers, and the numbers of one area (50 per page, most reviewed first).
- `GET /carriers` and `GET /carriers/{slug}?page=0` — the same per original mobile carrier.

`{number}` is international: `00421905123456` or `%2B421905123456` (URL-encode the `+` as `%2B`); spaces and dashes are fine.

## Example

```
curl https://callerrating.com/api/v1/numbers/00421905123456
curl "https://callerrating.com/api/v1/feed?limit=5"
curl https://callerrating.com/api/v1/areas/bratislava?country=SK
```

## Errors

Errors are JSON `{"error": "CODE", "message": "…"}` (some add `details`):

- `404 INVALID_NUMBER` — not a valid phone number
- `404 SHORT_CODE` — an SMS short code, not a phone number; `details.url` is its page path (`/sms/<code>`)
- `404 SMS_SENDER` — text that reads as an SMS sender name (`DPD`); `details.url` is its page path (`/sms/<slug>`)
- `404 FOREIGN_NUMBER` — a number of another country; each site covers only its own. `details.url` is the number on its country's site (null if there is none)
- `404 AREA_NOT_FOUND` / `CARRIER_NOT_FOUND` — unknown slug (take it from `/areas` or `/carriers`)
- `410 SUPPRESSED` — the number was removed at its holder's request
- `429 RATE_LIMITED` — wait the `Retry-After` seconds ([limits](limits.md))

## Reviews are opinions

Reviews are written by members of the public. Show them as what other people reported, not as facts, and link the number's page so readers see the context and can add their own experience.

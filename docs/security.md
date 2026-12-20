---
title: "Security and vulnerability disclosure"
---

# Security and vulnerability disclosure

CallerRating welcomes reports of security vulnerabilities from researchers acting in good faith. This policy is linked from `https://callerrating.com/.well-known/security.txt` (RFC 9116).

## How to report

- E-mail **info@callerrating.com** with the subject "Security", in English or the language of any of our sites.
- Describe the issue, the affected URL or endpoint, the steps to reproduce it and its impact. A proof of concept helps.
- Please give us 90 days to fix the issue before you publish anything.

We confirm receipt within 5 working days, keep you informed and credit you on this page if you wish once the issue is fixed.

## Scope

- https://callerrating.com and dialo.sk, dialo.cz, dialo.lv, dialo.pt, dialo.lt, dialo.es, dialo.gr, dialo.fi, dialo.ee, dialu.pl, alodi.ro, dialu.hu, diala.it, dialu.de, alodi.fr, nl.dialo.be, fr.dialo.be (web pages, the comment form)
- the public API (`/api/v1`), the MCP server (`/mcp`) and the A2A agent (`/a2a`)
- `api.dialo.sk` (the ingestion API)

Out of scope: reports from automated scanners without a demonstrated impact, missing security headers without an exploit, rate limits being reachable, denial-of-service and volumetric tests, social engineering, physical attacks, and third-party services (Cloudflare, Google Analytics).

## Rules (safe harbour)

- Don't access, change or delete other people's data beyond the minimum needed to show the issue, and don't keep it.
- Don't degrade the service: no load tests, no automated mass submissions, no spam in the comment form.
- Don't post reviews with exploit payloads on real numbers; use a number you own.

If you follow these rules we won't pursue legal action over your research and will work with you on the fix.

## Rewards

This is a vulnerability disclosure programme without paid bounties: we say thank you and give public credit, not money.

## Thanks

No reports yet.

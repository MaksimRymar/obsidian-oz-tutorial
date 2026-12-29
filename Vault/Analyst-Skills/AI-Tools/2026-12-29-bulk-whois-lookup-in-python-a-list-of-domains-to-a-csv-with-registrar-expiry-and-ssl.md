---
title: 'Bulk WHOIS lookup in Python: a list of domains to a CSV with registrar, expiry
  and SSL'
date: '2026-12-29'
source: https://dev.to/andriyvk/bulk-whois-lookup-in-python-a-list-of-domains-to-a-csv-with-registrar-expiry-and-ssl-2hc1
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#tool'
related:
- '[[2026-10-05-bulk-domain-age-expiry-and-dns-audit-in-python-rdap-with-whois-fallback]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-11-22-factreel-012-is-out-and-im-looking-for-first-time-contributors-11-open-issues-none-needs-api-keys]]'
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
- '[[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]'
- '[[2026-08-20-apify-store-scraper-market-intelligence-on-every-public-actor-in-2026]]'
status: unread
---

> **TL;DR:** One domain is easy to look up by hand. Fifty are not: each registry has its own server, its own wording and its own limit of requests. Here is a script that takes a text file with domains and writes a CSV: taken or free,…

## What’s new and why it matters
One domain is easy to look up by hand. Fifty are not: each registry has its own server, its own wording and its own limit of requests. Here is a script that takes a text file with domains and writes a CSV: taken or free, registrar, dates, certificate. I ran it on 300 addresses, 240 popular sites and 60 names I made up: no site was called free and no made-up name was called taken . Disclosure: I built the tool used here, Domain WHOIS, DNS & SSL Checker on Apify. Its source code is open: AndriyVK/-apify-document-tools . The list Save it as domains.txt . Full links are fine too, the tool takes th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/andriyvk/bulk-whois-lookup-in-python-a-list-of-domains-to-a-csv-with-registrar-expiry-and-ssl-2hc1

## Related notes
- [[2026-10-05-bulk-domain-age-expiry-and-dns-audit-in-python-rdap-with-whois-fallback]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-11-22-factreel-012-is-out-and-im-looking-for-first-time-contributors-11-open-issues-none-needs-api-keys]]
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
- [[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]
- [[2026-08-20-apify-store-scraper-market-intelligence-on-every-public-actor-in-2026]]

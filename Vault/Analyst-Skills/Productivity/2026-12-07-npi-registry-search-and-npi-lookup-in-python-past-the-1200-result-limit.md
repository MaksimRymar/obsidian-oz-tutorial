---
title: NPI Registry search and NPI lookup in Python, past the 1,200-result limit
date: '2026-12-07'
source: https://dev.to/aurelix_solutions/npi-registry-search-and-npi-lookup-in-python-past-the-1200-result-limit-511p
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#python'
- '#tool'
related:
- '[[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]'
- '[[2026-12-06-monitor-us-chapter-11-business-cases-from-court-rss-feeds-in-python]]'
- '[[2026-11-23-instagram-reel-to-text-in-python-transcripts-hooks-and-captions-no-login]]'
- '[[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]'
- '[[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
status: unread
---

> **TL;DR:** The NPI Registry that CMS publishes from NPPES lists every US healthcare provider and organization with a National Provider Identifier. One search of the registry stops at 1,200 records, and a state on its own is not a v…

## What’s new and why it matters
The NPI Registry that CMS publishes from NPPES lists every US healthcare provider and organization with a National Provider Identifier. One search of the registry stops at 1,200 records, and a state on its own is not a valid search. This post searches the registry from Python with one flat row per NPI, reaches past the 1,200 cap, looks up a list of NPI numbers, and then turns a search into a feed of newly registered providers. Disclosure: I'm Aurelix, and I built NPI Lookup & Registry Search , the tool used here. It's a paid tool (prices below). What each row holds npi , entity_type (Organizat…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/aurelix_solutions/npi-registry-search-and-npi-lookup-in-python-past-the-1200-result-limit-511p

## Related notes
- [[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]
- [[2026-12-06-monitor-us-chapter-11-business-cases-from-court-rss-feeds-in-python]]
- [[2026-11-23-instagram-reel-to-text-in-python-transcripts-hooks-and-captions-no-login]]
- [[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]
- [[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]

---
title: Amap POI Data for China Local SEO Research
date: '2026-11-29'
source: https://dev.to/loserrrrrrrrrrrc/amap-poi-data-for-china-local-seo-research-524f
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-27-google-maps-scraper-how-to-get-places-phones-hours-as-json-or-csv-python-api-no-code]]'
- '[[2026-09-23-null-zero-absent-a-three-state-gate-for-ai-drafted-api-docs]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-21-i-ran-a-contract-check-against-the-swagger-petstore-here-is-what-came-back]]'
- '[[2026-11-08-48-hour-field-notes-same-prompt-two-json-shapes-and-a-validator-that-passed-both]]'
status: unread
---

> **TL;DR:** Same URL. Yesterday it answered with JSON. Today it answered with 85 KB of HTML. Not an error page — the actual search shell, HTTP 200, Content-Type: text/html , every asset reference intact. r.json() threw, which is the…

## What’s new and why it matters
Same URL. Yesterday it answered with JSON. Today it answered with 85 KB of HTML. Not an error page — the actual search shell, HTTP 200, Content-Type: text/html , every asset reference intact. r.json() threw, which is the good outcome. The bad outcome is the version where your parser tolerates it and writes an empty row. The old path was /service/poiInfo . The live one is /service/poiInfoPlan . Nobody announced the change; the old URL simply started serving the front-end shell, which means any scraper pointed at it has been quietly returning nothing for however long. That was the first of two s…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/loserrrrrrrrrrrc/amap-poi-data-for-china-local-seo-research-524f

## Related notes
- [[2026-10-27-google-maps-scraper-how-to-get-places-phones-hours-as-json-or-csv-python-api-no-code]]
- [[2026-09-23-null-zero-absent-a-three-state-gate-for-ai-drafted-api-docs]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-21-i-ran-a-contract-check-against-the-swagger-petstore-here-is-what-came-back]]
- [[2026-11-08-48-hour-field-notes-same-prompt-two-json-shapes-and-a-validator-that-passed-both]]

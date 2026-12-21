---
title: 'Scraping TikTok''s Mobile API: 18 Modes, Transcripts, and Hidden Metrics'
date: '2026-12-21'
source: https://dev.to/pro100chok/scraping-tiktoks-mobile-api-18-modes-transcripts-and-hidden-metrics-5526
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]'
- '[[2026-11-05-getting-ebay-search-results-and-prices-as-json-with-python-no-api-key-no-browser]]'
- '[[2026-11-09-how-to-get-job-listings-from-seek-new-zealand-with-an-api-python-node-or-no-code]]'
- '[[2026-10-27-google-maps-scraper-how-to-get-places-phones-hours-as-json-or-csv-python-api-no-code]]'
- '[[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** If you have ever scraped tiktok.com in a headless browser, you know the two things that go wrong immediately: aggressive captchas and missing data. The web frontend simply omits fields that the mobile app receives in eve…

## What’s new and why it matters
If you have ever scraped tiktok.com in a headless browser, you know the two things that go wrong immediately: aggressive captchas and missing data. The web frontend simply omits fields that the mobile app receives in every feed response. TikTok Mobile API Scraper talks directly to TikTok's mobile app endpoints across 18 scrapeType modes: profiles , videos , comments , followers , following , search_videos , search_users , hashtags , sounds , places , playlists , live , search_sounds , search_hashtags , search_live , transcripts , trending , and mixed . Before picking a tool, it helps to draw a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/pro100chok/scraping-tiktoks-mobile-api-18-modes-transcripts-and-hidden-metrics-5526

## Related notes
- [[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]
- [[2026-11-05-getting-ebay-search-results-and-prices-as-json-with-python-no-api-key-no-browser]]
- [[2026-11-09-how-to-get-job-listings-from-seek-new-zealand-with-an-api-python-node-or-no-code]]
- [[2026-10-27-google-maps-scraper-how-to-get-places-phones-hours-as-json-or-csv-python-api-no-code]]
- [[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

---
title: 'Smart ring logs in Python: how many distinct nights occur in both exports?'
date: '2026-12-21'
source: https://dev.to/benny_w/smart-ring-logs-in-python-how-many-distinct-nights-occur-in-both-exports-4jdn
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
- '#tutorial'
related:
- '[[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]'
- '[[2026-08-06-building-an-mcp-tool-call-test-rig-with-the-python-sdk-in-2026]]'
- '[[2026-12-16-two-purchase-orders-three-models-one-wrong-answer-reproducing-22-in-sqlite]]'
- '[[2026-10-29-track-hotel-prices-for-any-city-into-a-spreadsheet-with-python]]'
- '[[2026-09-08-one-cell-many-values-when-a-column-holds-a-list]]'
- '[[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]'
status: unread
---

> **TL;DR:** Updated: 2026-12-21 TL;DR — The intersection includes just night 1 even though a row join would return four matches. Normalize the time zone and day boundary first. Why do duplicate dates inflate a join? Count distinct d…

## What’s new and why it matters
Updated: 2026-12-21 TL;DR — The intersection includes just night 1 even though a row join would return four matches. Normalize the time zone and day boundary first. Why do duplicate dates inflate a join? Count distinct dates on each side before taking the intersection. Preserve the left-only and right-only keys to explain any difference. A join over raw rows can multiply a single night by the number of copies in each file and hide the absence of other nights. Test environment Input (two lists of night keys) Output Failure boundary Python 3.9.6 [1,1,2],[1,1,3] ([1],[2],[3]) Normalize the time z…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/benny_w/smart-ring-logs-in-python-how-many-distinct-nights-occur-in-both-exports-4jdn

## Related notes
- [[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]
- [[2026-08-06-building-an-mcp-tool-call-test-rig-with-the-python-sdk-in-2026]]
- [[2026-12-16-two-purchase-orders-three-models-one-wrong-answer-reproducing-22-in-sqlite]]
- [[2026-10-29-track-hotel-prices-for-any-city-into-a-spreadsheet-with-python]]
- [[2026-09-08-one-cell-many-values-when-a-column-holds-a-list]]
- [[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]

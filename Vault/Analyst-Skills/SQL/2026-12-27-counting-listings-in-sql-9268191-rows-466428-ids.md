---
title: 'Counting listings in SQL: 9,268,191 rows, 466,428 IDs'
date: '2026-12-27'
source: https://dev.to/scrapeit/counting-listings-in-sql-9268191-rows-466428-ids-fck
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]'
- '[[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]'
- '[[2026-12-16-how-to-make-an-excel-or-csv-export-power-bi-ready-with-python]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-11-17-debugging-sql-should-be-just-like-debugging-code]]'
status: unread
---

> **TL;DR:** A vehicle listings export contained 9,268,191 observations with an ID. We counted 466,428 distinct listing IDs. What should the other 8,801,763 rows contribute to a report? For an inventory count, you need a snapshot. Fo…

## What’s new and why it matters
A vehicle listings export contained 9,268,191 observations with an ID. We counted 466,428 distinct listing IDs. What should the other 8,801,763 rows contribute to a report? For an inventory count, you need a snapshot. For a price history, the second time you saw the same ID might be the most valuable row in the file. Pick the key before writing DISTINCT We checked 256 AutoScout24 files dated November 25 through December 26, 2026. A listing could appear on multiple days. Keeping one row per advId across the entire window removed 94.97% of keyed observations. That counts IDs seen at any point in…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/scrapeit/counting-listings-in-sql-9268191-rows-466428-ids-fck

## Related notes
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]
- [[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]
- [[2026-12-16-how-to-make-an-excel-or-csv-export-power-bi-ready-with-python]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-11-17-debugging-sql-should-be-just-like-debugging-code]]

---
title: The line I wanted SQLite to lose was below SCAN
date: '2026-12-28'
source: https://dev.to/panditshivam/the-line-i-wanted-sqlite-to-lose-was-below-scan-29pb
domain: SQL
relevance: 🔴
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-11-30-how-database-indexes-work-b-trees-explained]]'
- '[[2026-10-10-sql-indexes-explained-for-people-who-just-got-yelled-at-by-a-slow-dashboard]]'
- '[[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
status: unread
---

> **TL;DR:** The line I wanted SQLite to lose was below SCAN SCAN tags USE TEMP B-TREE FOR ORDER BY I kept the scan. The temporary sort went from 1 to 0 and the same 50 tags came back in the same order. That’s the part I’d want in a…

## What’s new and why it matters
The line I wanted SQLite to lose was below SCAN SCAN tags USE TEMP B-TREE FOR ORDER BY I kept the scan. The temporary sort went from 1 to 0 and the same 50 tags came back in the same order. That’s the part I’d want in a query review. A recent DEV post described an agent getting a faster query and then inventing the explanation. I tried a small sorting job where I could check the explanation against the actual instructions SQLite produced. Why does go come before api? I loaded the names from the DEV tags API into a local SQLite table. For a compact tag picker I wanted short names first, with al…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/panditshivam/the-line-i-wanted-sqlite-to-lose-was-below-scan-29pb

## Related notes
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-11-30-how-database-indexes-work-b-trees-explained]]
- [[2026-10-10-sql-indexes-explained-for-people-who-just-got-yelled-at-by-a-slow-dashboard]]
- [[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]

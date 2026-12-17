---
title: 'UNION vs UNION ALL: a 90 ms sort, and a 0.11 ms that never read a row'
date: '2026-12-17'
source: https://dev.to/autocatsol/union-vs-union-all-a-90-ms-sort-and-a-011-ms-that-never-read-a-row-11l2
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
status: unread
---

> **TL;DR:** Two queries, one word apart, on two tables of 300,000 rows each with 200,000 ids in common. UNION ALL returned 600,000 rows and UNION returned 400,000, and the timings I measured were 0.11 ms against 93.84 ms. That is a…

## What’s new and why it matters
Two queries, one word apart, on two tables of 300,000 rows each with 200,000 ids in common. UNION ALL returned 600,000 rows and UNION returned 400,000, and the timings I measured were 0.11 ms against 93.84 ms. That is a factor of 850, and most of it is not the set operator. I ran this on SQLite 3.46.1 through CPython 3.12.16, both tables in memory, every query run three times and the fastest kept. The row counts match what the same experiment is usually quoted with. The times, when measured four different ways, tell a more useful story than a single ratio. What the plan says EXPLAIN QUERY PLAN…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/autocatsol/union-vs-union-all-a-90-ms-sort-and-a-011-ms-that-never-read-a-row-11l2

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]

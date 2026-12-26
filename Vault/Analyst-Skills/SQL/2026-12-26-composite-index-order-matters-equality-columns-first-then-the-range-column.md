---
title: 'Composite index order matters: equality columns first, then the range column'
date: '2026-12-26'
source: https://dev.to/codevistapro/composite-index-order-matters-equality-columns-first-then-the-range-column-18ch
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-03-02-database-indexing-explained-how-to-make-your-queries-1000x-faster]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-08-30-when-to-index-a-table-a-practical-guide-for-analysts]]'
- '[[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]'
- '[[2026-11-12-sql-server-index-tuning-for-beginners-a-practical-guide]]'
status: unread
---

> **TL;DR:** Adding a composite index doesn't automatically make a slow query fast. The order of the columns inside that index can be the difference between a 1 ms lookup and a full range scan that throws away most of the rows it rea…

## What’s new and why it matters
Adding a composite index doesn't automatically make a slow query fast. The order of the columns inside that index can be the difference between a 1 ms lookup and a full range scan that throws away most of the rows it reads. The query Consider a common dashboard query that fetches open orders for a single month, newest first: SELECT id , customer_id , total , placed_at FROM orders WHERE status = 'OPEN' AND placed_at >= '2025-06-01' AND placed_at < '2025-07-01' ORDER BY placed_at DESC ; You have two columns in the WHERE clause: status (filtered with = ) and placed_at (filtered with a date range…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/codevistapro/composite-index-order-matters-equality-columns-first-then-the-range-column-18ch

## Related notes
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-03-02-database-indexing-explained-how-to-make-your-queries-1000x-faster]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-08-30-when-to-index-a-table-a-practical-guide-for-analysts]]
- [[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]
- [[2026-11-12-sql-server-index-tuning-for-beginners-a-practical-guide]]

---
title: Your index exists, so why is the query still slow? Check for a function on
  the column
date: '2026-12-20'
source: https://dev.to/codevistapro/your-index-exists-so-why-is-the-query-still-slow-check-for-a-function-on-the-column-4ab
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]'
- '[[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-12-17-your-sql-query-is-right-but-slow-7-rewrites-that-let-the-index-do-its-job]]'
- '[[2026-10-29-sargable-queries-in-sql-server-why-functions-in-where-slow-you-down]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
status: unread
---

> **TL;DR:** You add an index on a date column, run the report again, and it is still slow. The index is there, but the query never gets to use it. One very common reason is a function wrapped around the indexed column in the WHERE c…

## What’s new and why it matters
You add an index on a date column, run the report again, and it is still slow. The index is there, but the query never gets to use it. One very common reason is a function wrapped around the indexed column in the WHERE clause. The pattern Filtering orders for one month often gets written like this: SELECT DATE ( placed_at ) AS day , SUM ( total ) AS revenue FROM orders WHERE YEAR ( placed_at ) = 2025 AND MONTH ( placed_at ) = 3 GROUP BY DATE ( placed_at ) ; To evaluate YEAR(placed_at) and MONTH(placed_at) , the database has to compute those functions for each row before it can compare the resu…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/codevistapro/your-index-exists-so-why-is-the-query-still-slow-check-for-a-function-on-the-column-4ab

## Related notes
- [[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]
- [[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-12-17-your-sql-query-is-right-but-slow-7-rewrites-that-let-the-index-do-its-job]]
- [[2026-10-29-sargable-queries-in-sql-server-why-functions-in-where-slow-you-down]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]

---
title: 'SQL Date & Time Cheat Sheet: DATE_TRUNC, INTERVAL & DATEDIFF'
date: '2026-12-29'
source: https://dev.to/deskcheatsheet/sql-date-time-cheat-sheet-datetrunc-interval-datediff-1c29
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#support-analytics'
- '#tool'
- '#zendesk'
related:
- '[[2026-12-26-filtered-indexes-in-sql-server-smaller-faster-indexes-for-selective-queries]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-10-29-sargable-queries-in-sql-server-why-functions-in-where-slow-you-down]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-05-04-sql-date-time-functions-a-practical-guide-for-real-world-queries]]'
status: unread
---

> **TL;DR:** Date and time syntax differs sharply across PostgreSQL, MySQL, and SQL Server (T-SQL). This desk reference maps the five most common temporal operations—truncation, interval arithmetic, date differences, component extrac…

## What’s new and why it matters
Date and time syntax differs sharply across PostgreSQL, MySQL, and SQL Server (T-SQL). This desk reference maps the five most common temporal operations—truncation, interval arithmetic, date differences, component extraction, and current timestamps—to copy-ready SQL for each engine. Quick Reference Cheat Sheet Task PostgreSQL MySQL SQL Server (T-SQL) Current timestamp CURRENT_TIMESTAMP CURRENT_TIMESTAMP CURRENT_TIMESTAMP or SYSDATETIMEOFFSET() Truncate to month DATE_TRUNC('month', ts) DATE_FORMAT(ts, '%Y-%m-01') DATETRUNC(month, ts) Add 7 days ts + INTERVAL '7 days' ts + INTERVAL 7 DAY DATEADD…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/deskcheatsheet/sql-date-time-cheat-sheet-datetrunc-interval-datediff-1c29

## Related notes
- [[2026-12-26-filtered-indexes-in-sql-server-smaller-faster-indexes-for-selective-queries]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-10-29-sargable-queries-in-sql-server-why-functions-in-where-slow-you-down]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-05-04-sql-date-time-functions-a-practical-guide-for-real-world-queries]]

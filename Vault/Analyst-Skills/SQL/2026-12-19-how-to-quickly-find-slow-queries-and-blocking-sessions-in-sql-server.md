---
title: How to Quickly Find Slow Queries and Blocking Sessions in SQL Server
date: '2026-12-19'
source: https://dev.to/robert_ix_78e3aecc19b4051/how-to-quickly-find-slow-queries-and-blocking-sessions-in-sql-server-1kkd
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-05-20-learning-sql-as-if-you-built-it-yourself]]'
- '[[2026-11-09-database-indexing-101-how-to-stop-slow-sql-queries-before-they-kill-your-app]]'
- '[[2026-11-13-how-to-find-slow-queries-in-sql-server-dmvs-and-query-store]]'
- '[[2026-11-06-how-to-read-a-sql-server-execution-plan-beginners-guide]]'
- '[[2026-02-28-clustered-vs-non-clustered-index-in-sqlcomplete-guide-with-examples]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
status: unread
---

> **TL;DR:** When a production SQL Server slows down, the last thing you want to do is dig through ten StackOverflow tabs looking for safe diagnostic queries. Here are two lightweight, read-only T-SQL scripts you can keep handy in SS…

## What’s new and why it matters
When a production SQL Server slows down, the last thing you want to do is dig through ten StackOverflow tabs looking for safe diagnostic queries. Here are two lightweight, read-only T-SQL scripts you can keep handy in SSMS or Azure Data Studio to pinpoint performance bottlenecks in seconds. 1. Find the Top 20 Slowest Queries (by Average CPU Time) Instead of guessing which query is hogging resources, this DMV query pulls the heaviest statements currently in the plan cache, sorted by average CPU time: SELECT TOP 20 qs . execution_count AS ExecutionCount , CAST ( qs . total_worker_time / 1000.0 A…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/robert_ix_78e3aecc19b4051/how-to-quickly-find-slow-queries-and-blocking-sessions-in-sql-server-1kkd

## Related notes
- [[2026-05-20-learning-sql-as-if-you-built-it-yourself]]
- [[2026-11-09-database-indexing-101-how-to-stop-slow-sql-queries-before-they-kill-your-app]]
- [[2026-11-13-how-to-find-slow-queries-in-sql-server-dmvs-and-query-store]]
- [[2026-11-06-how-to-read-a-sql-server-execution-plan-beginners-guide]]
- [[2026-02-28-clustered-vs-non-clustered-index-in-sqlcomplete-guide-with-examples]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]

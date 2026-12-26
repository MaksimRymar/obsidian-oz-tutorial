---
title: How a MySQL Query Went from 35 Seconds to 2.55 Seconds
date: '2026-12-25'
source: https://dev.to/yuandatabase/how-a-mysql-query-went-from-35-seconds-to-255-seconds-1a17
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-09-27-how-to-catch-a-missing-index-in-a-test-when-your-test-table-has-20-rows]]'
- '[[2026-04-17-i-tested-postgresql-on-5-million-rows-heres-what-actually-makes-queries-fast]]'
- '[[2026-11-22-from-sql-text-to-an-execution-plan-query-planning-join-algorithms-and-index-selection]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
status: unread
---

> **TL;DR:** An InnoDB secondary-index lookup may require a second lookup into the clustered primary-key index to retrieve the full row. This case shows how using the primary key changed the execution time of a slow query. The slow q…

## What’s new and why it matters
An InnoDB secondary-index lookup may require a second lookup into the clustered primary-key index to retrieve the full row. This case shows how using the primary key changed the execution time of a slow query. The slow query A customer reported a slow SQL statement. It took 35 seconds in my test, and the execution plan showed that it did not use an index. Why the optimizer chose a full scan I checked the selectivity of the columns in the WHERE clause. Other than start_time , the columns had low selectivity. The table held nearly five million rows and occupied close to 2 GB. mysql> select min(s…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yuandatabase/how-a-mysql-query-went-from-35-seconds-to-255-seconds-1a17

## Related notes
- [[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-09-27-how-to-catch-a-missing-index-in-a-test-when-your-test-table-has-20-rows]]
- [[2026-04-17-i-tested-postgresql-on-5-million-rows-heres-what-actually-makes-queries-fast]]
- [[2026-11-22-from-sql-text-to-an-execution-plan-query-planning-join-algorithms-and-index-selection]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]

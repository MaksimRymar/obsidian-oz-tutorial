---
title: Tuning PostgreSQL work_mem for Your Workload
date: '2027-01-02'
source: https://dev.to/yuandatabase/tuning-postgresql-workmem-for-your-workload-22cb
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#zendesk'
related:
- '[[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
- '[[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]'
status: unread
---

> **TL;DR:** In PostgreSQL, work_mem sets the base memory budget for individual query operations, such as sorts and hash joins, before they spill to temporary files. Set it too low, and spills can slow queries significantly. Set it t…

## What’s new and why it matters
In PostgreSQL, work_mem sets the base memory budget for individual query operations, such as sorts and hash joins, before they spill to temporary files. Set it too low, and spills can slow queries significantly. Set it too high, and concurrent queries can exhaust available memory. This post explains how work_mem affects query execution, how to monitor memory pressure and disk spills, and how to choose a setting for your workload. How work_mem Changes Query Execution We'll run three experiments to see how work_mem affects sorting, hash joins, and hash aggregation. Each experiment runs the same…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yuandatabase/tuning-postgresql-workmem-for-your-workload-22cb

## Related notes
- [[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]
- [[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]

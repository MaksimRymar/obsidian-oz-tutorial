---
title: 'WHERE vs GROUP BY vs HAVING: Filtering Rows, Grouping Them, Filtering Groups'
date: '2026-12-06'
source: https://dev.to/abdeldjalilchougui/where-vs-group-by-vs-having-filtering-rows-grouping-them-filtering-groups-349
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
- '[[2026-03-08-understanding-group-by-in-sql]]'
- '[[2026-10-12-where-vs-having-in-sql-a-simple-way-to-understand-the-difference]]'
status: unread
---

> **TL;DR:** Three clauses, one query, and a classic error message: aggregate functions are not allowed in WHERE . The fix is easy once you see that the three clauses work at different stages: WHERE filters rows , before any grouping…

## What’s new and why it matters
Three clauses, one query, and a classic error message: aggregate functions are not allowed in WHERE . The fix is easy once you see that the three clauses work at different stages: WHERE filters rows , before any grouping. GROUP BY turns the remaining rows into groups , one result row per group. HAVING filters groups , after aggregates like SUM or COUNT are computed. One example table orders id | customer | city | status | amount ---+----------+---------+----------+------- 1 | Amina | Algiers | paid | 1200 2 | Karim | Oran | paid | 400 3 | Amina | Algiers | refunded | 800 4 | Sara | Algiers | p…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/abdeldjalilchougui/where-vs-group-by-vs-having-filtering-rows-grouping-them-filtering-groups-349

## Related notes
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]
- [[2026-03-08-understanding-group-by-in-sql]]
- [[2026-10-12-where-vs-having-in-sql-a-simple-way-to-understand-the-difference]]

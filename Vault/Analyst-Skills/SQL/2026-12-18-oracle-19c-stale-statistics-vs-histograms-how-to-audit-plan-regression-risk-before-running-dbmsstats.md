---
title: 'Oracle 19c Stale Statistics vs. Histograms: How to Audit Plan Regression Risk
  Before Running DBMS_STATS'
date: '2026-12-18'
source: https://dev.to/masterdatatraining/oracle-19c-stale-statistics-vs-histograms-how-to-audit-plan-regression-risk-before-running-438n
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]'
- '[[2026-03-03-sql-joins-window-functions-the-skills-that-separate-analysts-from-beginners]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
status: unread
---

> **TL;DR:** When a critical Oracle 19c query suddenly jumps from 120ms to 5 seconds right after a maintenance window, DBAs often reach for DBMS_STATS.GATHER_TABLE_STATS immediately, or blame stale statistics without checking what hi…

## What’s new and why it matters
When a critical Oracle 19c query suddenly jumps from 120ms to 5 seconds right after a maintenance window, DBAs often reach for DBMS_STATS.GATHER_TABLE_STATS immediately, or blame stale statistics without checking what histograms already exist on skewed columns. Sometimes stale stats are indeed the culprit, especially on fast-growing queue tables or newly loaded partitions. Other times, blindly re-gathering statistics with METHOD_OPT => 'FOR ALL COLUMNS SIZE AUTO' creates or reshapes a histogram that flips a healthy execution plan across dozens of OLTP queries. Before running DBMS_STATS in prod…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/masterdatatraining/oracle-19c-stale-statistics-vs-histograms-how-to-audit-plan-regression-risk-before-running-438n

## Related notes
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]
- [[2026-03-03-sql-joins-window-functions-the-skills-that-separate-analysts-from-beginners]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]

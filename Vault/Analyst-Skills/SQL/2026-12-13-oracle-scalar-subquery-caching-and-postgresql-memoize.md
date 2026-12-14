---
title: Oracle scalar subquery caching and PostgreSQL Memoize
date: '2026-12-13'
source: https://dev.to/franckpachot/oracle-scalar-subquery-caching-and-postgresql-memoize-1cjm
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#sql'
- '#tool'
related:
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-09-09-sql-joins]]'
- '[[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-09-15-sql-joins-explained]]'
status: unread
---

> **TL;DR:** A question on DBA Stack Exchange compares two execution plans. There are 10,000 rows in an outer table, but only ten distinct values of the correlation key. A scalar subquery calculates the maximum inner value for that k…

## What’s new and why it matters
A question on DBA Stack Exchange compares two execution plans. There are 10,000 rows in an outer table, but only ten distinct values of the correlation key. A scalar subquery calculates the maximum inner value for that key. Oracle Database reports ten Starts for the aggregate. PostgreSQL reports loops=10000 . The question mentions enable_memoize . It is enabled. Why doesn't PostgreSQL remember the ten answers? In my answer , I distinguished two mechanisms: Oracle's scalar subquery caching and PostgreSQL's Memoize . They can avoid the same repeated calculation, but they do not apply to the same…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/franckpachot/oracle-scalar-subquery-caching-and-postgresql-memoize-1cjm

## Related notes
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-09-09-sql-joins]]
- [[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-09-15-sql-joins-explained]]

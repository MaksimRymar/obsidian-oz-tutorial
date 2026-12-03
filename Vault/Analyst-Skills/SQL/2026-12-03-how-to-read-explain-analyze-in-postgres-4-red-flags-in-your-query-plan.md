---
title: 'How to Read EXPLAIN ANALYZE in Postgres: 4 Red Flags in Your Query Plan'
date: '2026-12-03'
source: https://dev.to/refactorly/how-to-read-explain-analyze-in-postgres-4-red-flags-in-your-query-plan-d5p
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
- '[[2026-11-12-stop-using-offset-for-pagination-keyset-pagination-is-10000x-faster-on-deep-pages]]'
- '[[2026-06-17-lie-to-the-postgres-planner-explain-your-query-at-10000-the-rows]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-09-07-why-adding-an-index-wont-fix-your-slow-count-in-postgresql]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
status: unread
---

> **TL;DR:** Your query is slow and you don't know why. Postgres will tell you, if you can read its answer. Below is a walkthrough of real EXPLAIN ANALYZE output from PostgreSQL 17.7, on an orders table with 2,000,000 rows. We'll dec…

## What’s new and why it matters
Your query is slow and you don't know why. Postgres will tell you, if you can read its answer. Below is a walkthrough of real EXPLAIN ANALYZE output from PostgreSQL 17.7, on an orders table with 2,000,000 rows. We'll decode every number, then look at four red flags. The first one takes a query from 196 ms to 9 ms. Prefer video? Here’s the 3-minute version: EXPLAIN vs EXPLAIN ANALYZE -- the plan and estimates (doesn't run the query) EXPLAIN SELECT . . . ; -- runs the query: real times, real row counts, I/O EXPLAIN ( ANALYZE , BUFFERS ) SELECT . . . ; ANALYZE really executes the statement. For I…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/refactorly/how-to-read-explain-analyze-in-postgres-4-red-flags-in-your-query-plan-d5p

## Related notes
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]
- [[2026-11-12-stop-using-offset-for-pagination-keyset-pagination-is-10000x-faster-on-deep-pages]]
- [[2026-06-17-lie-to-the-postgres-planner-explain-your-query-at-10000-the-rows]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-09-07-why-adding-an-index-wont-fix-your-slow-count-in-postgresql]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]

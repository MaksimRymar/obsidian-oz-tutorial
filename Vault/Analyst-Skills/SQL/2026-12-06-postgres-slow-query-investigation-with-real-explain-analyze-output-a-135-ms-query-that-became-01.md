---
title: 'Postgres Slow Query Investigation With Real EXPLAIN ANALYZE Output: A 135
  ms Query That Became 0.1'
date: '2026-12-06'
source: https://medium.com/engineering-playbook/postgres-slow-query-investigation-with-real-explain-analyze-output-a-135-ms-query-that-became-0-1-295c22fd3df1?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-19-the-same-query-went-from-007-ms-to-151-ms-on-its-6th-run-because-postgres-switched-to-a-generic-plan]]'
- '[[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]'
- '[[2026-12-03-how-to-read-explain-analyze-in-postgres-4-red-flags-in-your-query-plan]]'
- '[[2026-11-28-10-postgresql-query-mistakes-that-slow-down-your-database-and-how-to-fix-them]]'
- '[[2026-10-20-postgresql-performance-tuning-15-production-problems-that-make-backend-apis-slow-2027-guide]]'
- '[[2026-05-11-postgresql-query-optimization-from-2-seconds-to-2-milliseconds]]'
status: unread
---

> **TL;DR:** Everything here was run on a real PostgreSQL 16 with 3 million rows: the setup script, the plans before and after, the buffer counts, the… Continue reading on ProdRescue Engineering Mastery »

## What’s new and why it matters
Everything here was run on a real PostgreSQL 16 with 3 million rows: the setup script, the plans before and after, the buffer counts, the… Continue reading on ProdRescue Engineering Mastery »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/engineering-playbook/postgres-slow-query-investigation-with-real-explain-analyze-output-a-135-ms-query-that-became-0-1-295c22fd3df1?source=rss------sql-5

## Related notes
- [[2026-11-19-the-same-query-went-from-007-ms-to-151-ms-on-its-6th-run-because-postgres-switched-to-a-generic-plan]]
- [[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]
- [[2026-12-03-how-to-read-explain-analyze-in-postgres-4-red-flags-in-your-query-plan]]
- [[2026-11-28-10-postgresql-query-mistakes-that-slow-down-your-database-and-how-to-fix-them]]
- [[2026-10-20-postgresql-performance-tuning-15-production-problems-that-make-backend-apis-slow-2027-guide]]
- [[2026-05-11-postgresql-query-optimization-from-2-seconds-to-2-milliseconds]]

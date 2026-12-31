---
title: Why Your PostgreSQL Query Ignores Your Index (5 Real Reasons)
date: '2026-12-31'
source: https://dev.to/tutocore/why-your-postgresql-query-ignores-your-index-5-real-reasons-3ffo
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-30-5-postgresql-indexing-mistakes-that-quietly-slow-down-queries]]'
- '[[2026-02-27-sql-query-optimization-15-techniques-to-speed-up-your-database-2026]]'
- '[[2026-11-12-5-reasons-your-sql-index-is-being-ignored-and-how-to-fix-them]]'
- '[[2026-05-01-postgresql-where-clause-optimization]]'
- '[[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]'
- '[[2026-11-30-how-database-indexes-work-b-trees-explained]]'
status: unread
---

> **TL;DR:** You added a B-Tree index to a slow column, ran EXPLAIN ANALYZE , and PostgreSQL still chose a Seq Scan . Before assuming the planner is broken, check these five common causes. 1. Wrapping the indexed column in a function…

## What’s new and why it matters
You added a B-Tree index to a slow column, ran EXPLAIN ANALYZE , and PostgreSQL still chose a Seq Scan . Before assuming the planner is broken, check these five common causes. 1. Wrapping the indexed column in a function -- Cannot use a standard index on email SELECT * FROM users WHERE LOWER ( email ) = 'asha@example.com' ; If you need case-insensitive lookups, create an expression index: CREATE INDEX idx_users_lower_email ON users (LOWER(email)); (or use citext ). 2. Leading wildcards in LIKE LIKE 'ana%' can use a standard B-Tree index because the prefix is anchored. LIKE '%ana%' cannot—unles…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tutocore/why-your-postgresql-query-ignores-your-index-5-real-reasons-3ffo

## Related notes
- [[2026-11-30-5-postgresql-indexing-mistakes-that-quietly-slow-down-queries]]
- [[2026-02-27-sql-query-optimization-15-techniques-to-speed-up-your-database-2026]]
- [[2026-11-12-5-reasons-your-sql-index-is-being-ignored-and-how-to-fix-them]]
- [[2026-05-01-postgresql-where-clause-optimization]]
- [[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]
- [[2026-11-30-how-database-indexes-work-b-trees-explained]]

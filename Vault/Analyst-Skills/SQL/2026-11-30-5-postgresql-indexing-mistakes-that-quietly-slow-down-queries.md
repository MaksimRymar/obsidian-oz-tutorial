---
title: 5 PostgreSQL Indexing Mistakes That Quietly Slow Down Queries
date: '2026-11-30'
source: https://dev.to/itsmill/5-postgresql-indexing-mistakes-that-quietly-slow-down-queries-35o4
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]'
- '[[2026-03-02-database-indexing-explained-how-to-make-your-queries-1000x-faster]]'
- '[[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
- '[[2026-07-04-database-indexing-and-query-optimization-for-python-developers]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
status: unread
---

> **TL;DR:** Adding an index in PostgreSQL feels like an instant performance fix, right up until a query still takes hundreds of milliseconds in production. Creating an index does not guarantee the query planner will use it. Here are…

## What’s new and why it matters
Adding an index in PostgreSQL feels like an instant performance fix, right up until a query still takes hundreds of milliseconds in production. Creating an index does not guarantee the query planner will use it. Here are five common indexing mistakes that force PostgreSQL back into sequential scans or unnecessary heap lookups, along with how to spot and fix each one using EXPLAIN ANALYZE . All the runnable SQL from this post is on GitHub at itsmill/postgres-indexing-examples . Test Table Setup To see the planner decisions clearly, create an orders table with 200,000 rows where 5% of orders are…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/itsmill/5-postgresql-indexing-mistakes-that-quietly-slow-down-queries-35o4

## Related notes
- [[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]
- [[2026-03-02-database-indexing-explained-how-to-make-your-queries-1000x-faster]]
- [[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]
- [[2026-07-04-database-indexing-and-query-optimization-for-python-developers]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]

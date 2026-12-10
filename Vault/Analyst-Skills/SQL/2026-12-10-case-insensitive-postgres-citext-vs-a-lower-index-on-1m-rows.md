---
title: 'Case-Insensitive Postgres: citext vs a lower() Index on 1M Rows'
date: '2026-12-10'
source: https://martin128.medium.com/case-insensitive-postgres-citext-vs-a-lower-index-on-1m-rows-7446e4d9a698?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-27-101-queries-for-one-page-raw-sql-vs-an-orm]]'
- '[[2026-11-17-using-claude-to-write-postgres-money-and-date-queries-4-type-traps-that-are-off-by-a-penny-or-a]]'
- '[[2026-09-07-sql-for-beginners-window-functions-vs-group-by]]'
- '[[2026-11-10-postgres-offset-vs-keyset-pagination-up-to-9-seconds-vs-007-ms-on-10m-rows]]'
- '[[2026-11-29-postgres-json-vs-jsonb-only-jsonb-can-use-a-gin-index]]'
status: unread
---

> **TL;DR:** Both approaches use an index and answer in well under a millisecond. The real differences show up in ORDER BY, unique constraints, and one… Continue reading on Medium »

## What’s new and why it matters
Both approaches use an index and answer in well under a millisecond. The real differences show up in ORDER BY, unique constraints, and one… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://martin128.medium.com/case-insensitive-postgres-citext-vs-a-lower-index-on-1m-rows-7446e4d9a698?source=rss------sql-5

## Related notes
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-27-101-queries-for-one-page-raw-sql-vs-an-orm]]
- [[2026-11-17-using-claude-to-write-postgres-money-and-date-queries-4-type-traps-that-are-off-by-a-penny-or-a]]
- [[2026-09-07-sql-for-beginners-window-functions-vs-group-by]]
- [[2026-11-10-postgres-offset-vs-keyset-pagination-up-to-9-seconds-vs-007-ms-on-10m-rows]]
- [[2026-11-29-postgres-json-vs-jsonb-only-jsonb-can-use-a-gin-index]]

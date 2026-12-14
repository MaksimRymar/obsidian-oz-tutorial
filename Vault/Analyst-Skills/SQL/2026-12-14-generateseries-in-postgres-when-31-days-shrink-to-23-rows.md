---
title: 'generate_series in Postgres: When 31 Days Shrink to 23 Rows'
date: '2026-12-14'
source: https://martin128.medium.com/generate-series-in-postgres-when-31-days-shrink-to-23-rows-c84d6087d30c?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-10-19-group-by-having-and-aggregations-made-simple]]'
- '[[2026-07-13-what-can-data-analysts-do-when-ai-can-already-do-so-much]]'
- '[[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-10-27-shrink-a-postgres-index-by-indexing-only-the-rows-you-query]]'
- '[[2026-11-19-sql-in-depth-interactive-wasm-sqlite-3-workbench-database-internals-from-first-principles]]'
status: unread
---

> **TL;DR:** A GROUP BY over the rows can only emit days that actually have sales, so empty days quietly vanish. generate_series builds the full… Continue reading on Medium »

## What’s new and why it matters
A GROUP BY over the rows can only emit days that actually have sales, so empty days quietly vanish. generate_series builds the full… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://martin128.medium.com/generate-series-in-postgres-when-31-days-shrink-to-23-rows-c84d6087d30c?source=rss------sql-5

## Related notes
- [[2026-10-19-group-by-having-and-aggregations-made-simple]]
- [[2026-07-13-what-can-data-analysts-do-when-ai-can-already-do-so-much]]
- [[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-10-27-shrink-a-postgres-index-by-indexing-only-the-rows-you-query]]
- [[2026-11-19-sql-in-depth-interactive-wasm-sqlite-3-workbench-database-internals-from-first-principles]]

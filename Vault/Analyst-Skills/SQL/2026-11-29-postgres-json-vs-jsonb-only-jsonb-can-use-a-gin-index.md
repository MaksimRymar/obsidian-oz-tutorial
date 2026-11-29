---
title: 'Postgres JSON vs JSONB: Only JSONB Can Use a GIN Index'
date: '2026-11-29'
source: https://martin128.medium.com/postgres-json-vs-jsonb-only-jsonb-can-use-a-gin-index-8815cb1e22dc?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-10-jsonb-vs-columns-in-postgresql-measured-on-2-million-rows]]'
- '[[2026-05-08-user-defined-functions-in-bigquery-ga4-use-cases]]'
- '[[2026-11-07-using-claude-to-add-postgres-indexes-4-reasons-postgres-ignores-your-index-tested-on-1-million]]'
- '[[2026-08-10-distinct-vs-group-by]]'
- '[[2026-04-19-sub-queries-vs-window-functions-vs-common-table-expressions-which-should-you-use-in-sql]]'
- '[[2026-09-27-how-database-indexes-work-a-billion-rows-in-19-ms]]'
status: unread
---

> **TL;DR:** Same 100k documents in both columns. jsonb costs a little more disk, but a GIN index takes a key lookup from 7 ms to 0.1 ms, and a json… Continue reading on Medium »

## What’s new and why it matters
Same 100k documents in both columns. jsonb costs a little more disk, but a GIN index takes a key lookup from 7 ms to 0.1 ms, and a json… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://martin128.medium.com/postgres-json-vs-jsonb-only-jsonb-can-use-a-gin-index-8815cb1e22dc?source=rss------sql-5

## Related notes
- [[2026-11-10-jsonb-vs-columns-in-postgresql-measured-on-2-million-rows]]
- [[2026-05-08-user-defined-functions-in-bigquery-ga4-use-cases]]
- [[2026-11-07-using-claude-to-add-postgres-indexes-4-reasons-postgres-ignores-your-index-tested-on-1-million]]
- [[2026-08-10-distinct-vs-group-by]]
- [[2026-04-19-sub-queries-vs-window-functions-vs-common-table-expressions-which-should-you-use-in-sql]]
- [[2026-09-27-how-database-indexes-work-a-billion-rows-in-19-ms]]

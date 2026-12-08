---
title: 'Postgres BRIN vs B-tree: A 6856x Smaller Index on Time-Ordered Rows'
date: '2026-12-08'
source: https://martin128.medium.com/postgres-brin-vs-b-tree-a-6856x-smaller-index-on-time-ordered-rows-8c709cb184c2?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-11-07-using-claude-to-add-postgres-indexes-4-reasons-postgres-ignores-your-index-tested-on-1-million]]'
- '[[2026-09-13-i-built-14-postgres-indexes-on-the-same-10-million-rows-five-made-a-query-slower]]'
- '[[2026-10-27-shrink-a-postgres-index-by-indexing-only-the-rows-you-query]]'
- '[[2026-10-12-sql-injection-in-the-where-clause-breaking-out-of-a-hidden-category-filter-portswigger-lab]]'
- '[[2026-09-03-i-looked-for-the-row-count-where-duckdb-beats-sqlite-there-isnt-one]]'
- '[[2026-08-11-uuid-vs-bigint-what-happens-when-your-database-hits-200m-rows]]'
status: unread
---

> **TL;DR:** On 10 million append-only rows a BRIN index came out at 32 kB where the B-tree was 214 MB, but the B-tree still won the narrow lookups… Continue reading on Medium »

## What’s new and why it matters
On 10 million append-only rows a BRIN index came out at 32 kB where the B-tree was 214 MB, but the B-tree still won the narrow lookups… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://martin128.medium.com/postgres-brin-vs-b-tree-a-6856x-smaller-index-on-time-ordered-rows-8c709cb184c2?source=rss------sql-5

## Related notes
- [[2026-11-07-using-claude-to-add-postgres-indexes-4-reasons-postgres-ignores-your-index-tested-on-1-million]]
- [[2026-09-13-i-built-14-postgres-indexes-on-the-same-10-million-rows-five-made-a-query-slower]]
- [[2026-10-27-shrink-a-postgres-index-by-indexing-only-the-rows-you-query]]
- [[2026-10-12-sql-injection-in-the-where-clause-breaking-out-of-a-hidden-category-filter-portswigger-lab]]
- [[2026-09-03-i-looked-for-the-row-count-where-duckdb-beats-sqlite-there-isnt-one]]
- [[2026-08-11-uuid-vs-bigint-what-happens-when-your-database-hits-200m-rows]]

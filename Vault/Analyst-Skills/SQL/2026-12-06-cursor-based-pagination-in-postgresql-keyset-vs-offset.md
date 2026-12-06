---
title: Cursor-Based Pagination in PostgreSQL (Keyset vs OFFSET)
date: '2026-12-06'
source: https://dev.to/mathiaspaulenko/cursor-based-pagination-in-postgresql-keyset-vs-offset-39ej
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-03-replacing-deep-offset-pagination-in-d1-rows-read-and-inserts-between-pages]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-10-22-why-offset-pagination-is-killing-your-postgresql-queries-and-how-to-implement-keyset-pagination-in-nodejs]]'
status: unread
---

> **TL;DR:** The deep-page problem, measured I didn't want to publish another “OFFSET is slow” post, so I put both queries on PostgreSQL 17.12 in Docker and measured them over 1.2 million rows. Then I tried to break the cursor implem…

## What’s new and why it matters
The deep-page problem, measured I didn't want to publish another “OFFSET is slow” post, so I put both queries on PostgreSQL 17.12 in Docker and measured them over 1.2 million rows. Then I tried to break the cursor implementation in the ways real data breaks it: duplicate timestamps, backward navigation, NULL sort keys, mixed sort directions, filter changes, deletes, and rows that arrive late. The setup was boring on purpose: page size 20, three runs per query, and only rows matching this filter: status = 'published' AND deleted_at IS NULL When I say depth below, I mean how many rows the client…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mathiaspaulenko/cursor-based-pagination-in-postgresql-keyset-vs-offset-39ej

## Related notes
- [[2026-10-03-replacing-deep-offset-pagination-in-d1-rows-read-and-inserts-between-pages]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-10-22-why-offset-pagination-is-killing-your-postgresql-queries-and-how-to-implement-keyset-pagination-in-nodejs]]

---
title: How do I change a column type in Postgres without a long table rewrite?
date: '2026-12-31'
source: https://dev.to/omqkhafi/how-do-i-change-a-column-type-in-postgres-without-a-long-table-rewrite-3299
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-22-why-does-alter-table-hang-and-block-every-query-in-postgres]]'
- '[[2026-12-26-which-lock-does-your-alter-table-take-measured-on-postgresql-15-to-19]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]'
- '[[2026-12-15-alter-column-type-when-it-rewrites-the-table-and-the-cases-that-skip-it]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
status: unread
---

> **TL;DR:** Short answer. Check first whether the change rewrites the table at all. varchar(50) to varchar(200) , varchar to text , and timestamp to timestamptz with TimeZone set to UTC changed only the catalog on a 2-million-row ta…

## What’s new and why it matters
Short answer. Check first whether the change rewrites the table at all. varchar(50) to varchar(200) , varchar to text , and timestamp to timestamptz with TimeZone set to UTC changed only the catalog on a 2-million-row table. integer to bigint rewrote the whole table and every index while holding an ACCESS EXCLUSIVE lock, and readers waited the whole time. For a change that rewrites, use expand and contract instead: add a new column, keep it in step with a trigger, backfill in small transactions, build the index concurrently, then swap in one short transaction. Tested on PostgreSQL 17.12, okmod…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/omqkhafi/how-do-i-change-a-column-type-in-postgres-without-a-long-table-rewrite-3299

## Related notes
- [[2026-12-22-why-does-alter-table-hang-and-block-every-query-in-postgres]]
- [[2026-12-26-which-lock-does-your-alter-table-take-measured-on-postgresql-15-to-19]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]
- [[2026-12-15-alter-column-type-when-it-rewrites-the-table-and-the-cases-that-skip-it]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]

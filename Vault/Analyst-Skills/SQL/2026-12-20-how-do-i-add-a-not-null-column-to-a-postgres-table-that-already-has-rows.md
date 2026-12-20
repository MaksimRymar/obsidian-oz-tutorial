---
title: How do I add a NOT NULL column to a Postgres table that already has rows?
date: '2026-12-20'
source: https://dev.to/omqkhafi/how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows-i2
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]'
status: unread
---

> **TL;DR:** Short answer. ALTER TABLE … ADD COLUMN … NOT NULL with no default fails on any table that has rows, because every existing row would get NULL. If one constant fits every old row, add the column with that constant as its…

## What’s new and why it matters
Short answer. ALTER TABLE … ADD COLUMN … NOT NULL with no default fails on any table that has rows, because every existing row would get NULL. If one constant fits every old row, add the column with that constant as its default: it is a catalog-only change, even on a million rows, and you can drop the default afterwards. If the value has to be computed per row, add the column nullable, backfill it in batches, add a CHECK (col IS NOT NULL) NOT VALID , validate it, then SET NOT NULL , which skips its scan because the check already proves it. Tested on PostgreSQL 17.12, okmodel 0.12.2, and Bun 1.…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/omqkhafi/how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows-i2

## Related notes
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]

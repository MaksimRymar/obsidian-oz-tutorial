---
title: Your migration added an index and locked the table. Use CREATE INDEX CONCURRENTLY.
date: '2026-12-21'
source: https://dev.to/bzucker4/your-migration-added-an-index-and-locked-the-table-use-create-index-concurrently-5e98
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]'
- '[[2026-12-12-the-index-that-is-not-there-when-create-index-concurrently-fails]]'
- '[[2026-08-26-the-postgres-insert-that-fails-right-after-a-successful-load]]'
- '[[2026-11-30-5-postgresql-indexing-mistakes-that-quietly-slow-down-queries]]'
- '[[2026-12-05-sql-server-merge-statement-pitfalls-and-a-safer-upsert-pattern]]'
- '[[2026-11-11-mysql-enum-vs-check-constraint-which-value-list-changes-copy-the-table]]'
status: unread
---

> **TL;DR:** A migration like this looks harmless: create index idx_orders_customer_id on orders ( customer_id ) ; On a small table it finishes before you notice. On a table with tens of millions of rows it can take minutes, and for…

## What’s new and why it matters
A migration like this looks harmless: create index idx_orders_customer_id on orders ( customer_id ) ; On a small table it finishes before you notice. On a table with tens of millions of rows it can take minutes, and for that whole time Postgres holds a lock that blocks every insert , update and delete on orders . Reads keep working, writes queue up, requests time out, and your checkout page goes down during a "safe" deploy. Build it without blocking writes Postgres can build an index while writes continue: create index concurrently idx_orders_customer_id on orders ( customer_id ) ; It takes lo…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bzucker4/your-migration-added-an-index-and-locked-the-table-use-create-index-concurrently-5e98

## Related notes
- [[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]
- [[2026-12-12-the-index-that-is-not-there-when-create-index-concurrently-fails]]
- [[2026-08-26-the-postgres-insert-that-fails-right-after-a-successful-load]]
- [[2026-11-30-5-postgresql-indexing-mistakes-that-quietly-slow-down-queries]]
- [[2026-12-05-sql-server-merge-statement-pitfalls-and-a-safer-upsert-pattern]]
- [[2026-11-11-mysql-enum-vs-check-constraint-which-value-list-changes-copy-the-table]]

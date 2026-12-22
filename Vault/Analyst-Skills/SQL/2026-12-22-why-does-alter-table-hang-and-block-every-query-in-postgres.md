---
title: Why does ALTER TABLE hang and block every query in Postgres?
date: '2026-12-22'
source: https://dev.to/omqkhafi/why-does-alter-table-hang-and-block-every-query-in-postgres-3inj
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-18-alter-table-is-waiting-for-a-lock-what-to-do-in-the-next-30-seconds]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
- '[[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]'
- '[[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]'
status: unread
---

> **TL;DR:** Short answer. Almost every ALTER TABLE needs an ACCESS EXCLUSIVE lock, which conflicts with a plain SELECT . If any open transaction has read the table, even one idle in a transaction, the ALTER waits at the head of the…

## What’s new and why it matters
Short answer. Almost every ALTER TABLE needs an ACCESS EXCLUSIVE lock, which conflicts with a plain SELECT . If any open transaction has read the table, even one idle in a transaction, the ALTER waits at the head of the lock queue, and every later query — reads included — queues behind it. A catalog-only change then lasts as long as that transaction stays open. Never let a migration wait without a limit: set lock_timeout so the ALTER gives up fast, retry it, and end abandoned transactions with idle_in_transaction_session_timeout . Tested on PostgreSQL 17.12, okmodel 0.12.2, and Bun 1.4.4. pid…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/omqkhafi/why-does-alter-table-hang-and-block-every-query-in-postgres-3inj

## Related notes
- [[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-18-alter-table-is-waiting-for-a-lock-what-to-do-in-the-next-30-seconds]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]
- [[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]
- [[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]

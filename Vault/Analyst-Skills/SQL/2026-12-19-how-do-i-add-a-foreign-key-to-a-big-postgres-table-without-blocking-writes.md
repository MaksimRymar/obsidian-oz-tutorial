---
title: How do I add a foreign key to a big Postgres table without blocking writes?
date: '2026-12-19'
source: https://dev.to/omqkhafi/how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes-1273
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]'
- '[[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]'
status: unread
---

> **TL;DR:** Short answer. ALTER TABLE … ADD FOREIGN KEY checks every existing row while it holds a SHARE ROW EXCLUSIVE lock on both tables, so inserts and updates on the child and the parent wait for the whole scan, and if one old r…

## What’s new and why it matters
Short answer. ALTER TABLE … ADD FOREIGN KEY checks every existing row while it holds a SHARE ROW EXCLUSIVE lock on both tables, so inserts and updates on the child and the parent wait for the whole scan, and if one old row doesn't match, the scan fails at the end and you got nothing for the wait. Split it in two: ADD CONSTRAINT … NOT VALID (a few milliseconds, and new writes are checked from that moment), repair the old rows, then VALIDATE CONSTRAINT in a separate transaction, which scans under locks that let reads and writes through. The same two steps work for a CHECK . Tested on PostgreSQL…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/omqkhafi/how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes-1273

## Related notes
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]
- [[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]

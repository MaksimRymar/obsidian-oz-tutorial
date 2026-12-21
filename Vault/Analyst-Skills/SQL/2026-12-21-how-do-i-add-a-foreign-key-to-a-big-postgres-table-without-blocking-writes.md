---
title: How do I add a foreign key to a big Postgres table without blocking writes?
date: '2026-12-21'
source: https://medium.com/@omqkhafi/how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes-6c0715d982dc?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]'
- '[[2026-05-18-alter-in-sql-server-modify-tables-without-breaking-your-pipeline]]'
- '[[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]'
- '[[2026-12-20-why-deleting-one-user-takes-so-long]]'
- '[[2026-12-19-stop-dropping-foreign-keys-for-speed-postgres-just-made-those-inserts-2x-faster]]'
status: unread
---

> **TL;DR:** Short answer. ALTER TABLE … ADD FOREIGN KEY checks every existing row while it holds a SHARE ROW EXCLUSIVE lock on both tables, so inserts… Continue reading on Medium »

## What’s new and why it matters
Short answer. ALTER TABLE … ADD FOREIGN KEY checks every existing row while it holds a SHARE ROW EXCLUSIVE lock on both tables, so inserts… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@omqkhafi/how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes-6c0715d982dc?source=rss------sql-5

## Related notes
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]
- [[2026-05-18-alter-in-sql-server-modify-tables-without-breaking-your-pipeline]]
- [[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]
- [[2026-12-20-why-deleting-one-user-takes-so-long]]
- [[2026-12-19-stop-dropping-foreign-keys-for-speed-postgres-just-made-those-inserts-2x-faster]]

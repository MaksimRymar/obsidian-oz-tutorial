---
title: 'DELETE vs TRUNCATE vs DROP: Which One Removes What'
date: '2026-12-06'
source: https://dev.to/abdeldjalilchougui/delete-vs-truncate-vs-drop-which-one-removes-what-4jfk
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-20-sql-server-columnstore-indexes-fast-reporting-on-large-tables]]'
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]'
status: unread
---

> **TL;DR:** All three commands make data disappear, and all three can ruin your day if you pick the wrong one. The difference is in what they remove and how : DELETE removes some or all rows , one by one. TRUNCATE removes all rows a…

## What’s new and why it matters
All three commands make data disappear, and all three can ruin your day if you pick the wrong one. The difference is in what they remove and how : DELETE removes some or all rows , one by one. TRUNCATE removes all rows at once, keeping the empty table. DROP removes the table itself : rows, structure, indexes and all. DELETE FROM sessions WHERE expires_at < now ( ) ; -- some rows TRUNCATE TABLE staging_import ; -- all rows, table stays DROP TABLE old_reports ; -- the table is gone Side by side DELETE TRUNCATE DROP Removes Rows matching WHERE All rows Table and its data Table structure Kept Kept…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/abdeldjalilchougui/delete-vs-truncate-vs-drop-which-one-removes-what-4jfk

## Related notes
- [[2026-11-20-sql-server-columnstore-indexes-fast-reporting-on-large-tables]]
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]

---
title: Why Deleting One User Takes So Long
date: '2026-12-20'
source: https://medium.com/@tl77/why-deleting-one-user-takes-so-long-9648367a9bea?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-09-27-how-database-indexes-work-a-billion-rows-in-19-ms]]'
- '[[2026-11-11-sqlite-foreign-keys-do-not-create-child-indexes-inspect-a-parent-deletion-plan]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-08-30-when-to-index-a-table-a-practical-guide-for-analysts]]'
- '[[2026-04-15-the-missing-foreign-key-index-that-degrades-delete-performance]]'
- '[[2026-09-13-how-mysql-foreign-keys-changed-from-57-to-84-lts]]'
status: unread
---

> **TL;DR:** Postgres never indexes the referencing side of a foreign key, so every delete on the parent can scan whole child tables. One CREATE INDEX… Continue reading on Medium »

## What’s new and why it matters
Postgres never indexes the referencing side of a foreign key, so every delete on the parent can scan whole child tables. One CREATE INDEX… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@tl77/why-deleting-one-user-takes-so-long-9648367a9bea?source=rss------sql-5

## Related notes
- [[2026-09-27-how-database-indexes-work-a-billion-rows-in-19-ms]]
- [[2026-11-11-sqlite-foreign-keys-do-not-create-child-indexes-inspect-a-parent-deletion-plan]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-08-30-when-to-index-a-table-a-practical-guide-for-analysts]]
- [[2026-04-15-the-missing-foreign-key-index-that-degrades-delete-performance]]
- [[2026-09-13-how-mysql-foreign-keys-changed-from-57-to-84-lts]]

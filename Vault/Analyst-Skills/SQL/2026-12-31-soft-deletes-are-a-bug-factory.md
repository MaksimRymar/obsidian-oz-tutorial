---
title: Soft Deletes Are a Bug Factory
date: '2026-12-31'
source: https://dev.to/polliog/soft-deletes-are-a-bug-factory-45ed
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-12-05-deleting-a-sqlite-mirror-table-nothing-had-read-in-a-year]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-12-24-seven-just-in-case-indexes-made-my-bulk-insert-6x-slower-and-write-57x-the-wal]]'
- '[[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
status: unread
---

> **TL;DR:** It's the most innocent migration in the world: ALTER TABLE customers ADD COLUMN deleted_at timestamptz ; Nobody argues with it in code review. Data is never lost, support can undo mistakes, and "delete" becomes a harmles…

## What’s new and why it matters
It's the most innocent migration in the world: ALTER TABLE customers ADD COLUMN deleted_at timestamptz ; Nobody argues with it in code review. Data is never lost, support can undo mistakes, and "delete" becomes a harmless UPDATE . It costs one nullable column. It also adds a rule to your system: every query, join, constraint and upsert that touches this table, now and forever, has to remember that some rows aren't really there. The database doesn't know that rule. It lives in your team's memory. That's my problem with soft deletes. Not that they're slow (I measured, and mostly they aren't). Th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/polliog/soft-deletes-are-a-bug-factory-45ed

## Related notes
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-12-05-deleting-a-sqlite-mirror-table-nothing-had-read-in-a-year]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-12-24-seven-just-in-case-indexes-made-my-bulk-insert-6x-slower-and-write-57x-the-wal]]
- [[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]

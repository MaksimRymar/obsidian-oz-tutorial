---
title: PostgreSQL 19 ON CONFLICT DO SELECT vs Django get_or_create()
date: '2026-11-28'
source: https://dev.to/database-engineering/your-orms-getorcreate-vs-postgresql-19s-on-conflict-do-select-jpl
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
- '[[2026-11-16-why-select-before-insert-causes-duplicate-records]]'
- '[[2026-05-29-one-practical-sql-trigger-example-you-can-actually-use]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** TL;DR Django's get_or_create() handles concurrent inserts. It looks up the row, attempts an atomic insert on a miss, and retries the lookup after IntegrityError, if a database-enforced unique constraint matches the looku…

## What’s new and why it matters
TL;DR Django's get_or_create() handles concurrent inserts. It looks up the row, attempts an atomic insert on a miss, and retries the lookup after IntegrityError, if a database-enforced unique constraint matches the lookup arguments. It returns a hydrated model instance and a built-in created boolean. PostgreSQL 19 collapses the recovery branch. INSERT ... ON CONFLICT DO SELECT ... RETURNING inserts or returns the conflicting row in one statement, closing a Read Committed visibility gap that traps older CTE workarounds. It returns row values, not a model instance. A created indicator comes from…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/database-engineering/your-orms-getorcreate-vs-postgresql-19s-on-conflict-do-select-jpl

## Related notes
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]
- [[2026-11-16-why-select-before-insert-causes-duplicate-records]]
- [[2026-05-29-one-practical-sql-trigger-example-you-can-actually-use]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

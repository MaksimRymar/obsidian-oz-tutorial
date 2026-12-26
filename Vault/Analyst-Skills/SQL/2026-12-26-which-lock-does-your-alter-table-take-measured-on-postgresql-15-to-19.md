---
title: Which lock does your ALTER TABLE take? Measured on PostgreSQL 15 to 19
date: '2026-12-26'
source: https://dev.to/ricv/which-lock-does-your-alter-table-take-measured-on-postgresql-15-to-19-2220
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-22-why-does-alter-table-hang-and-block-every-query-in-postgres]]'
- '[[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
- '[[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
status: unread
---

> **TL;DR:** Most schema changes finish in milliseconds. The danger is rarely the work itself. It is the lock. An ALTER TABLE that needs an ACCESS EXCLUSIVE lock has to wait until every open transaction that touched the table is done…

## What’s new and why it matters
Most schema changes finish in milliseconds. The danger is rarely the work itself. It is the lock. An ALTER TABLE that needs an ACCESS EXCLUSIVE lock has to wait until every open transaction that touched the table is done. While it waits, every new query on that table, plain SELECT s included, queues behind it. So a change that takes 2 ms can stop your application for as long as your slowest open transaction. Before a migration runs, I want three answers for each statement: which lock it takes, whether it writes the table again, and whether it reads every row while holding the lock. The ALTER T…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ricv/which-lock-does-your-alter-table-take-measured-on-postgresql-15-to-19-2220

## Related notes
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-22-why-does-alter-table-hang-and-block-every-query-in-postgres]]
- [[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]
- [[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]

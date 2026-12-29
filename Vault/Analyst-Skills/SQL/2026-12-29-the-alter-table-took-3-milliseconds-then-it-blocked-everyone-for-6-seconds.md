---
title: The ALTER TABLE Took 3 Milliseconds. Then It Blocked Everyone for 6 Seconds.
date: '2026-12-29'
source: https://dev.to/a95yman/the-alter-table-took-3-milliseconds-then-it-blocked-everyone-for-6-seconds-566l
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-26-which-lock-does-your-alter-table-take-measured-on-postgresql-15-to-19]]'
- '[[2026-12-22-why-does-alter-table-hang-and-block-every-query-in-postgres]]'
- '[[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]'
- '[[2026-12-24-database-indexes-explained-with-slow-query-examples]]'
- '[[2026-09-29-one-long-select-one-alter-table-and-every-query-behind-them]]'
- '[[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]'
status: unread
---

> **TL;DR:** Adding a nullable column to a PostgreSQL table is one of the safest changes there is. No rows are rewritten. On the test table for this post it took 3 milliseconds. The same kind of statement, run a moment later, stopped…

## What’s new and why it matters
Adding a nullable column to a PostgreSQL table is one of the safest changes there is. No rows are rewritten. On the test table for this post it took 3 milliseconds. The same kind of statement, run a moment later, stopped every read on that table for six seconds. The only difference was that somebody was running a report. Five sessions and one table The table is called booking and has a thousand rows, so nothing here is slow because of size. The first session opens a transaction, reads the table, and stays open for eight seconds. Think of a report, an export, or a colleague who typed BEGIN in a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/a95yman/the-alter-table-took-3-milliseconds-then-it-blocked-everyone-for-6-seconds-566l

## Related notes
- [[2026-12-26-which-lock-does-your-alter-table-take-measured-on-postgresql-15-to-19]]
- [[2026-12-22-why-does-alter-table-hang-and-block-every-query-in-postgres]]
- [[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]
- [[2026-12-24-database-indexes-explained-with-slow-query-examples]]
- [[2026-09-29-one-long-select-one-alter-table-and-every-query-behind-them]]
- [[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]

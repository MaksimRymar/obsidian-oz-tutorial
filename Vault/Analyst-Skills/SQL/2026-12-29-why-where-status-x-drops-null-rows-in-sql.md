---
title: Why WHERE status != 'x' drops NULL rows in SQL
date: '2026-12-29'
source: https://dev.to/atomicreps/why-where-status-x-drops-null-rows-in-sql-435a
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]'
- '[[2026-12-17-how-a-valid-sql-join-turned-90-into-210]]'
status: unread
---

> **TL;DR:** A != filter on a column that allows NULL drops rows without an error, and the totals stop adding up. This tutorial shows why WHERE status != 'shipped' leaves out NULL rows, how to write the filter you meant, and how to c…

## What’s new and why it matters
A != filter on a column that allows NULL drops rows without an error, and the totals stop adding up. This tutorial shows why WHERE status != 'shipped' leaves out NULL rows, how to write the filter you meant, and how to check a count before you trust it. Every query below runs on PostgreSQL 16, and there are three questions at the end with the answers hidden. The setup Here is a table with 400 orders. 120 are shipped, 260 are pending, and 20 have no status yet, because the status is written by a job that has not run for them. CREATE TABLE orders ( id int , status text ) ; INSERT INTO orders SEL…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/atomicreps/why-where-status-x-drops-null-rows-in-sql-435a

## Related notes
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]
- [[2026-12-17-how-a-valid-sql-join-turned-90-into-210]]

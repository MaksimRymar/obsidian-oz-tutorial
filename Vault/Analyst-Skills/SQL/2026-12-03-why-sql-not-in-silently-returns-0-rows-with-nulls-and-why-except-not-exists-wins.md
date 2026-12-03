---
title: Why SQL NOT IN Silently Returns 0 Rows with NULLs (And Why EXCEPT / NOT EXISTS
  Wins)
date: '2026-12-03'
source: https://dev.to/bigoslate/why-sql-not-in-silently-returns-0-rows-with-nulls-and-why-except-not-exists-wins-405h
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]'
- '[[2026-11-09-database-indexing-101-how-to-stop-slow-sql-queries-before-they-kill-your-app]]'
- '[[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]'
- '[[2026-06-20-select-the-first-row-per-group-in-supabase-postgres]]'
- '[[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
status: unread
---

> **TL;DR:** One of the sneakiest production SQL bugs happens when you try to find rows in Table A that are missing from Table B: -- "Find all users who have NEVER had a cancelled order" SELECT user_id , email FROM users WHERE user_i…

## What’s new and why it matters
One of the sneakiest production SQL bugs happens when you try to find rows in Table A that are missing from Table B: -- "Find all users who have NEVER had a cancelled order" SELECT user_id , email FROM users WHERE user_id NOT IN ( SELECT user_id FROM cancelled_orders ) ; This query works fine in staging—until one guest checkout inserts a single row into cancelled_orders where user_id IS NULL . Suddenly, the query returns 0 rows ! Why NOT IN Collapses on a Single NULL In SQL, x NOT IN (101, 102, NULL) expands to: (x <> 101) AND (x <> 102) AND (x <> NULL) TRUE AND TRUE AND UNKNOWN ──► UNKNOWN! B…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bigoslate/why-sql-not-in-silently-returns-0-rows-with-nulls-and-why-except-not-exists-wins-405h

## Related notes
- [[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]
- [[2026-11-09-database-indexing-101-how-to-stop-slow-sql-queries-before-they-kill-your-app]]
- [[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]
- [[2026-06-20-select-the-first-row-per-group-in-supabase-postgres]]
- [[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]

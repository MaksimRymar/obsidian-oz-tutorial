---
title: Finding Gaps and Islands in SQL Without Self-Joins
date: '2027-01-02'
source: https://dev.to/pablo_moreno/finding-gaps-and-islands-in-sql-without-self-joins-42dm
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#career'
- '#sql'
- '#support-analytics'
related:
- '[[2026-07-01-10-sql-window-functions-that-separate-junior-from-senior-developers]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-03-09-sql-window-functions-dont-have-to-be-scary]]'
- '[[2026-12-21-formatting-sql-so-code-reviews-stop-hurting-6-habits-that-help]]'
- '[[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]'
- '[[2026-06-02-sql-cheat-sheet-clause-order-joins-aggregates-windows-2026]]'
status: unread
---

> **TL;DR:** If you've ever had to group consecutive login dates or active days per user in SQL, a self-join gets ugly fast. The gaps-and-islands pattern with ROW_NUMBER() solves it in one readable scan: WITH ranked AS ( SELECT user_…

## What’s new and why it matters
If you've ever had to group consecutive login dates or active days per user in SQL, a self-join gets ugly fast. The gaps-and-islands pattern with ROW_NUMBER() solves it in one readable scan: WITH ranked AS ( SELECT user_id , login_date , login_date - ( ROW_NUMBER ( ) OVER ( PARTITION BY user_id ORDER BY login_date ) ) :: int AS island_key FROM daily_logins ) SELECT user_id , MIN ( login_date ) AS streak_start , MAX ( login_date ) AS streak_end , COUNT (*) AS streak_days FROM ranked GROUP BY user_id, island_key ORDER BY streak_days DESC; Why it works: when login_date increases by 1 each day and…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/pablo_moreno/finding-gaps-and-islands-in-sql-without-self-joins-42dm

## Related notes
- [[2026-07-01-10-sql-window-functions-that-separate-junior-from-senior-developers]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-03-09-sql-window-functions-dont-have-to-be-scary]]
- [[2026-12-21-formatting-sql-so-code-reviews-stop-hurting-6-habits-that-help]]
- [[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]
- [[2026-06-02-sql-cheat-sheet-clause-order-joins-aggregates-windows-2026]]

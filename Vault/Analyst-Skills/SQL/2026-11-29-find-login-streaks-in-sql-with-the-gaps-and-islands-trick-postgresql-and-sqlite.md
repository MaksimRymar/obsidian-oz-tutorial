---
title: Find login streaks in SQL with the gaps-and-islands trick (PostgreSQL and SQLite)
date: '2026-11-29'
source: https://dev.to/dailydrillsapp/find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite-4phg
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
- '[[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-07-22-when-to-trust-ai-generated-sql-and-when-not-to]]'
- '[[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]'
status: unread
---

> **TL;DR:** "How many days in a row did each user log in?" sounds like it needs a loop. It doesn't. There's a short, well-known SQL pattern for it called gaps and islands : each run of consecutive days is an island, and the missing…

## What’s new and why it matters
"How many days in a row did each user log in?" sounds like it needs a loop. It doesn't. There's a short, well-known SQL pattern for it called gaps and islands : each run of consecutive days is an island, and the missing days between them are the gaps. This post builds the query step by step on a tiny table, then shows the mistakes that quietly give you wrong streaks. Every query and result below was run on PostgreSQL, and the SQLite version at the end was run on SQLite 3.46. The data One row per login, so a user can have several rows on the same day: CREATE TABLE logins ( user_id INTEGER , log…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dailydrillsapp/find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite-4phg

## Related notes
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]
- [[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-07-22-when-to-trust-ai-generated-sql-and-when-not-to]]
- [[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]

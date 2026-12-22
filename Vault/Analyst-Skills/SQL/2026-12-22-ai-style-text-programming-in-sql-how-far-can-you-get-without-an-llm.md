---
title: 'AI-Style Text Programming in SQL: How Far Can You Get Without an LLM?'
date: '2026-12-22'
source: https://dev.to/esproc_spl/ai-style-text-programming-in-sql-how-far-can-you-get-without-an-llm-1fij
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-03-09-sql-window-functions-dont-have-to-be-scary]]'
- '[[2026-11-04-sql-window-functions-clicked-when-i-stopped-collapsing-rows]]'
- '[[2026-09-14-keeping-strands-agents-honest-in-a-household-money-app]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
status: unread
---

> **TL;DR:** Simple SQL already looks like English, a kind of text programming. For example, find the orders over 100 in the orders table: SELECT * FROM orders WHERE amount > 100 But when the task gets complex and you need CTEs, wind…

## What’s new and why it matters
Simple SQL already looks like English, a kind of text programming. For example, find the orders over 100 in the orders table: SELECT * FROM orders WHERE amount > 100 But when the task gets complex and you need CTEs, window functions and the like, the keywords are still those English words, yet the SQL becomes less and less readable. Take this requirement: a table records time intervals for several accounts, the intervals overlap, and each account’s overlapping intervals must be merged into non-overlapping ones. The SQL looks like this: WITH t2 AS ( SELECT account_id, start_date, end_date, MAX(…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/esproc_spl/ai-style-text-programming-in-sql-how-far-can-you-get-without-an-llm-1fij

## Related notes
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-03-09-sql-window-functions-dont-have-to-be-scary]]
- [[2026-11-04-sql-window-functions-clicked-when-i-stopped-collapsing-rows]]
- [[2026-09-14-keeping-strands-agents-honest-in-a-household-money-app]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]

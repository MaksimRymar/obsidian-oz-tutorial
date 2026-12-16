---
title: 'NULL in SQL: 5 queries that lose rows without an error'
date: '2026-12-16'
source: https://dev.to/sudipta_biswas_f62468018f/null-in-sql-5-queries-that-lose-rows-without-an-error-3hjh
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
status: unread
---

> **TL;DR:** You have 7 customers, and 2 of them live in Pune. How many come back from this? SELECT name , city FROM customers WHERE city <> 'Pune' ; Most people say 5. The answer is 4, and SQL doesn't warn you about the missing one.…

## What’s new and why it matters
You have 7 customers, and 2 of them live in Pune. How many come back from this? SELECT name , city FROM customers WHERE city <> 'Pune' ; Most people say 5. The answer is 4, and SQL doesn't warn you about the missing one. The one idea behind all of this NULL means the value is missing or unknown. It isn't zero, and it isn't an empty string. Comparing anything with NULL gives unknown , not true or false. WHERE keeps only rows where the condition is true, so the unknown ones disappear. Every trap below is that same idea. The tables, if you want to run these yourself CREATE TABLE customers ( custo…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/sudipta_biswas_f62468018f/null-in-sql-5-queries-that-lose-rows-without-an-error-3hjh

## Related notes
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]

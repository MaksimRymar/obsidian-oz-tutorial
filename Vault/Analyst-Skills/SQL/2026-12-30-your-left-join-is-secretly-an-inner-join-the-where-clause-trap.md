---
title: 'Your LEFT JOIN is secretly an INNER JOIN: the WHERE clause trap'
date: '2026-12-30'
source: https://dev.to/guih/your-left-join-is-secretly-an-inner-join-the-where-clause-trap-3j79
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]'
- '[[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-12-29-three-sql-interview-patterns-for-missing-rows-duplicates-and-empty-results]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
status: unread
---

> **TL;DR:** "Show every customer with their number of paid orders, including customers with zero." So you reach for LEFT JOIN , and add a WHERE to keep only paid orders: SELECT c . name , COUNT ( o . id ) FROM customers c LEFT JOIN…

## What’s new and why it matters
"Show every customer with their number of paid orders, including customers with zero." So you reach for LEFT JOIN , and add a WHERE to keep only paid orders: SELECT c . name , COUNT ( o . id ) FROM customers c LEFT JOIN orders o ON o . customer_id = c . id WHERE o . status = 'paid' GROUP BY c . id ; The result only contains customers who have a paid order. No error, the zero rows just quietly vanish, which is why this one can live in a report for a long time. Reproduce it I used Python's built-in sqlite3 (SQLite 3.50.4): CREATE TABLE customers ( id INTEGER PRIMARY KEY , name TEXT ) ; CREATE TA…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/guih/your-left-join-is-secretly-an-inner-join-the-where-clause-trap-3j79

## Related notes
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]
- [[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-12-29-three-sql-interview-patterns-for-missing-rows-duplicates-and-empty-results]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]

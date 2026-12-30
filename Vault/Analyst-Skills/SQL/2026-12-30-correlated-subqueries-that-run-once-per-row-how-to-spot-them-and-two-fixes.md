---
title: 'Correlated subqueries that run once per row: how to spot them and two fixes'
date: '2026-12-30'
source: https://dev.to/codevistapro/correlated-subqueries-that-run-once-per-row-how-to-spot-them-and-two-fixes-4mb
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tutorial'
related:
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-12-20-your-index-exists-so-why-is-the-query-still-slow-check-for-a-function-on-the-column]]'
status: unread
---

> **TL;DR:** A correlated subquery is easy to write and easy to read. It is also one of the most common reasons a report that was fine in testing starts timing out once the tables grow. Here's how to spot one, why it gets slow, and t…

## What’s new and why it matters
A correlated subquery is easy to write and easy to read. It is also one of the most common reasons a report that was fine in testing starts timing out once the tables grow. Here's how to spot one, why it gets slow, and the two fixes I reach for first. The pattern SELECT p . id , p . name , ( SELECT SUM ( ol . qty ) FROM order_lines ol WHERE ol . product_id = p . id ) AS units_sold FROM products p WHERE p . category = 'Shoes' ; The inner query refers to p.id from the outer query. That makes it correlated : logically, it has to be evaluated once for every product row the outer query returns. Wit…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/codevistapro/correlated-subqueries-that-run-once-per-row-how-to-spot-them-and-two-fixes-4mb

## Related notes
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-12-20-your-index-exists-so-why-is-the-query-still-slow-check-for-a-function-on-the-column]]

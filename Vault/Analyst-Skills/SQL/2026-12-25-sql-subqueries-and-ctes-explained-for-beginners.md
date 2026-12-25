---
title: SQL Subqueries and CTEs Explained for Beginners
date: '2026-12-25'
source: https://dev.to/atuti_/sql-subqueries-and-ctes-explained-for-beginners-56n4
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-25-a-beginners-guide-to-sql-functions]]'
- '[[2026-09-10-subqueries-ctes-breaking-complex-queries-into-steps]]'
- '[[2026-04-30-subqueries-vs-ctes-in-sql-master-nested-queries-and-write-cleaner-smarter-code]]'
- '[[2026-07-22-sql-subqueries-a-query-inside-a-query-and-why-thats-powerful]]'
- '[[2026-10-14-subquery-vs-cte-in-sql-when-and-how-to-use-each]]'
- '[[2026-06-30-cte-vs-temporary-tables-in-sql-which-one-should-you-use]]'
status: unread
---

> **TL;DR:** Some questions take two steps. "Which orders are above average?" means finding the average first, then comparing each order to it. Subqueries and CTEs let you do both in one statement. Setup CREATE TABLE users ( user_id…

## What’s new and why it matters
Some questions take two steps. "Which orders are above average?" means finding the average first, then comparing each order to it. Subqueries and CTEs let you do both in one statement. Setup CREATE TABLE users ( user_id INT PRIMARY KEY , name VARCHAR ( 50 ) ) ; CREATE TABLE orders ( order_id INT PRIMARY KEY , user_id INT REFERENCES users ( user_id ) , amount DECIMAL ( 10 , 2 ) ) ; INSERT INTO users VALUES ( 1 , 'Alice' ) , ( 2 , 'Bob' ) , ( 3 , 'Charlie' ) ; INSERT INTO orders VALUES ( 101 , 1 , 1200.00 ) , ( 102 , 1 , 25.00 ) , ( 103 , 2 , 75.00 ) , ( 104 , NULL , 300.00 ) ; What is a Subquer…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/atuti_/sql-subqueries-and-ctes-explained-for-beginners-56n4

## Related notes
- [[2026-12-25-a-beginners-guide-to-sql-functions]]
- [[2026-09-10-subqueries-ctes-breaking-complex-queries-into-steps]]
- [[2026-04-30-subqueries-vs-ctes-in-sql-master-nested-queries-and-write-cleaner-smarter-code]]
- [[2026-07-22-sql-subqueries-a-query-inside-a-query-and-why-thats-powerful]]
- [[2026-10-14-subquery-vs-cte-in-sql-when-and-how-to-use-each]]
- [[2026-06-30-cte-vs-temporary-tables-in-sql-which-one-should-you-use]]

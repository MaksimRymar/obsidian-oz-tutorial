---
title: 'SQL COUNT(*) vs COUNT(column): What Is the Difference?'
date: '2026-12-24'
source: https://dev.to/kailas_warade_d2a15d1ef8a/sql-count-vs-countcolumn-what-is-the-difference-1a78
domain: SQL
relevance: 🟡
tags:
- '#career'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-23-sql-partition-by-explained-rank-employees-within-each-department]]'
- '[[2026-12-22-sql-delete-vs-truncate-vs-drop-do-you-know-the-difference]]'
- '[[2026-12-15-sql-stored-procedures-using-in-parameters-with-a-practical-example]]'
- '[[2026-12-21-sql-function-vs-stored-procedure-whats-the-real-difference]]'
- '[[2026-10-28-sql-select-statement-practical-examples-for-interview-preparation]]'
- '[[2026-12-11-sql-view-dependencies-what-happens-when-you-rename-a-column]]'
status: unread
---

> **TL;DR:** When working with SQL, counting records is one of the most common tasks. The "COUNT()" function makes this easy, but there is an important difference between "COUNT(*)", "COUNT(column)", and "COUNT(DISTINCT column)". A s…

## What’s new and why it matters
When working with SQL, counting records is one of the most common tasks. The "COUNT()" function makes this easy, but there is an important difference between "COUNT(*)", "COUNT(column)", and "COUNT(DISTINCT column)". A small misunderstanding can lead to incorrect results in reports and data analysis. Let's understand how each one works with a simple example. What Does COUNT(*) Do in SQL? "COUNT(*)" returns the total number of rows in a query result. It counts every row, including rows where some columns contain "NULL" values. Example: SELECT COUNT(*) FROM employees; If the employees table cont…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kailas_warade_d2a15d1ef8a/sql-count-vs-countcolumn-what-is-the-difference-1a78

## Related notes
- [[2026-11-23-sql-partition-by-explained-rank-employees-within-each-department]]
- [[2026-12-22-sql-delete-vs-truncate-vs-drop-do-you-know-the-difference]]
- [[2026-12-15-sql-stored-procedures-using-in-parameters-with-a-practical-example]]
- [[2026-12-21-sql-function-vs-stored-procedure-whats-the-real-difference]]
- [[2026-10-28-sql-select-statement-practical-examples-for-interview-preparation]]
- [[2026-12-11-sql-view-dependencies-what-happens-when-you-rename-a-column]]

---
title: Understand select query
date: '2026-12-29'
source: https://dev.to/pettter1/understand-select-query-bhm
domain: SQL
relevance: 🟡
tags:
- '#feature'
- '#sql'
related:
- '[[2026-12-28-databaseclassdiagramperesentastion]]'
- '[[2026-10-20-mastering-sql-window-functions-joins-common-table-expressions-ctes-and-subqueries-using-a-hospital-database]]'
- '[[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]'
- '[[2026-10-18-mastering-sql-window-functions-joins-ctes-and-subqueries]]'
- '[[2026-12-24-sql-count-vs-countcolumn-what-is-the-difference]]'
- '[[2026-04-21-sql-subquery-and-ctes-common-table-expressions]]'
status: unread
---

> **TL;DR:** Understanding SQL Queries and Date Functions SQL is a language used to manage information in databases. It helps users search, organise, and display data easily. One common command is SELECT, which allows users to choose…

## What’s new and why it matters
Understanding SQL Queries and Date Functions SQL is a language used to manage information in databases. It helps users search, organise, and display data easily. One common command is SELECT, which allows users to choose specific columns from a table. The WHERE command is used to find records that match certain conditions. For example, the following query finds people who had tablet02 on loan on 1 April 2026. SELECT Firstname, Surname FROM userlist WHERE Equipment = 'tablet02' AND date borrowed <= '2026-04-01' AND ( date returned > '2026-04-01' OR date returned IS NULL ); Another useful comman…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/pettter1/understand-select-query-bhm

## Related notes
- [[2026-12-28-databaseclassdiagramperesentastion]]
- [[2026-10-20-mastering-sql-window-functions-joins-common-table-expressions-ctes-and-subqueries-using-a-hospital-database]]
- [[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]
- [[2026-10-18-mastering-sql-window-functions-joins-ctes-and-subqueries]]
- [[2026-12-24-sql-count-vs-countcolumn-what-is-the-difference]]
- [[2026-04-21-sql-subquery-and-ctes-common-table-expressions]]

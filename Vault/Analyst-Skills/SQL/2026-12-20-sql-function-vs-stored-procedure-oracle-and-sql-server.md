---
title: SQL | Function vs Stored Procedure – Oracle and SQL Server
date: '2026-12-20'
source: https://dev.to/kailas_warade_d2a15d1ef8a/sql-function-vs-stored-procedure-oracle-and-sql-server-5gkf
domain: SQL
relevance: 🟡
tags:
- '#career'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-12-18-sql-update-statement-question-with-example]]'
- '[[2026-09-11-sql-subqueries-ctes-write-smarter-cleaner-queries]]'
- '[[2026-04-21-sql-subqueries-vs-ctes-a-guide-to-writing-better-queries]]'
- '[[2026-11-23-sql-partition-by-explained-rank-employees-within-each-department]]'
- '[[2026-06-15-cross-row-validation-risk-in-postgresql-check-constraints]]'
- '[[2026-12-15-sql-stored-procedures-using-in-parameters-with-a-practical-example]]'
status: unread
---

> **TL;DR:** One common question among SQL learners is: What is the difference between a Function and a Stored Procedure? Let's understand it with a simple example. Suppose you have an employee's monthly salary and want to calculate…

## What’s new and why it matters
One common question among SQL learners is: What is the difference between a Function and a Stored Procedure? Let's understand it with a simple example. Suppose you have an employee's monthly salary and want to calculate the annual salary. This is where a Function is useful. In Oracle (PL/SQL): CREATE OR REPLACE FUNCTION annual_salary ( p_salary NUMBER ) RETURN NUMBER IS BEGIN RETURN p_salary * 12; END; / In SQL Server (T-SQL): CREATE FUNCTION dbo.AnnualSalary (@Salary DECIMAL(10,2)) RETURNS DECIMAL(10,2) AS BEGIN RETURN @Salary * 12; END; GO In both databases, you can call the function in a SE…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kailas_warade_d2a15d1ef8a/sql-function-vs-stored-procedure-oracle-and-sql-server-5gkf

## Related notes
- [[2026-12-18-sql-update-statement-question-with-example]]
- [[2026-09-11-sql-subqueries-ctes-write-smarter-cleaner-queries]]
- [[2026-04-21-sql-subqueries-vs-ctes-a-guide-to-writing-better-queries]]
- [[2026-11-23-sql-partition-by-explained-rank-employees-within-each-department]]
- [[2026-06-15-cross-row-validation-risk-in-postgresql-check-constraints]]
- [[2026-12-15-sql-stored-procedures-using-in-parameters-with-a-practical-example]]

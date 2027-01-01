---
title: 'SQL CASE WHEN Cheat Sheet: Bucketing, Pivot Columns & NULL Safety'
date: '2026-12-31'
source: https://dev.to/deskcheatsheet/sql-case-when-cheat-sheet-bucketing-pivot-columns-null-safety-391m
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-09-09-sql-joins]]'
- '[[2026-12-26-sql-joins-cheat-sheet-inner-left-right-full-anti-join-examples]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]'
status: unread
---

> **TL;DR:** SQL CASE WHEN expressions let you bucket continuous metrics, pivot row-based categories into columns, and guard aggregations against NULL values inside a single standard query. Because every major engine—PostgreSQL 17/18…

## What’s new and why it matters
SQL CASE WHEN expressions let you bucket continuous metrics, pivot row-based categories into columns, and guard aggregations against NULL values inside a single standard query. Because every major engine—PostgreSQL 17/18, SQL Server, MySQL 8.4+, SQLite, BigQuery, and Snowflake—supports ANSI CASE , these patterns transfer cleanly across data stacks. Quick Reference Cheat Sheet Goal Copy-Ready Pattern Key Rule Value bucketing CASE WHEN amt >= 100 THEN 'High' ELSE 'Low' END Evaluates top-to-bottom; first match wins Conditional sum (pivot) SUM(CASE WHEN status = 'paid' THEN amt ELSE 0 END) Use ELS…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/deskcheatsheet/sql-case-when-cheat-sheet-bucketing-pivot-columns-null-safety-391m

## Related notes
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-09-09-sql-joins]]
- [[2026-12-26-sql-joins-cheat-sheet-inner-left-right-full-anti-join-examples]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]

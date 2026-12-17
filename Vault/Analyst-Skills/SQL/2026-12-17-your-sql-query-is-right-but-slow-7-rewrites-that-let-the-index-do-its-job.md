---
title: Your SQL query is right but slow. 7 rewrites that let the index do its job
date: '2026-12-17'
source: https://dev.to/uttej_i/your-sql-query-is-right-but-slow-7-rewrites-that-let-the-index-do-its-job-5ag8
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-07-04-why-your-database-index-gets-ignored-and-how-to-design-one-that-isnt]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
status: unread
---

> **TL;DR:** You add an index, run the query, and it's still slow. Often the index is fine. The query just doesn't let the database use it. The fix is usually a small rewrite. The tool to check it is EXPLAIN. Put EXPLAIN QUERY PLAN i…

## What’s new and why it matters
You add an index, run the query, and it's still slow. Often the index is fine. The query just doesn't let the database use it. The fix is usually a small rewrite. The tool to check it is EXPLAIN. Put EXPLAIN QUERY PLAN in front of a query in SQLite (or EXPLAIN in PostgreSQL and MySQL) and the database tells you how it plans to run it, without running it. In SQLite you'll mostly see two words. SCAN means it reads every row in the table. SEARCH ... USING INDEX means it jumps straight to the rows it needs. All the examples use these tables and indexes. CREATE TABLE sales ( id INTEGER PRIMARY KEY…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/uttej_i/your-sql-query-is-right-but-slow-7-rewrites-that-let-the-index-do-its-job-5ag8

## Related notes
- [[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-07-04-why-your-database-index-gets-ignored-and-how-to-design-one-that-isnt]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]
- [[2026-09-16-sql-joins-with-examples-of-each]]

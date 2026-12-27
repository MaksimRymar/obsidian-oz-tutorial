---
title: 'From Excel to SQL: VLOOKUP, PivotTables and SUMIFS, Side by Side'
date: '2026-12-27'
source: https://dev.to/yaelstudio/from-excel-to-sql-vlookup-pivottables-and-sumifs-side-by-side-40i9
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-04-19-sql-deep-dive-subqueries-vs-ctes-which-one-should-you-use]]'
status: unread
---

> **TL;DR:** From Excel to SQL: VLOOKUP, PivotTables and SUMIFS, Side by Side If you build reports in Excel, you already think in SQL. A lookup is a join, a PivotTable is a GROUP BY , and a SUMIFS is a WHERE plus an aggregate. The sy…

## What’s new and why it matters
From Excel to SQL: VLOOKUP, PivotTables and SUMIFS, Side by Side If you build reports in Excel, you already think in SQL. A lookup is a join, a PivotTable is a GROUP BY , and a SUMIFS is a WHERE plus an aggregate. The syntax changes; the questions stay the same. Every query below runs as written in SQLite 3.46 against these two small tables, so you can paste them into any SQLite client and compare output. CREATE TABLE customers ( customer_id INTEGER PRIMARY KEY , name TEXT , region TEXT ) ; CREATE TABLE orders ( order_id INTEGER PRIMARY KEY , customer_id INTEGER , order_date TEXT , status TEXT…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yaelstudio/from-excel-to-sql-vlookup-pivottables-and-sumifs-side-by-side-40i9

## Related notes
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-04-19-sql-deep-dive-subqueries-vs-ctes-which-one-should-you-use]]

---
title: 'Same Parquet data, same query: 34 ms or 407 ms'
date: '2027-01-02'
source: https://dev.to/classifyre/same-parquet-data-same-query-34-ms-or-407-ms-54ig
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-12-30-opening-a-15-gb-sql-dump-without-an-editor-dying]]'
- '[[2026-11-04-sql-window-functions-clicked-when-i-stopped-collapsing-rows]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
status: unread
---

> **TL;DR:** Two Parquet files. Same 20 million rows, same size on disk, same query. One answers in 34 ms, the other in 407 ms. The only difference is the order in which the rows were written. The experiment We made an orders table w…

## What’s new and why it matters
Two Parquet files. Same 20 million rows, same size on disk, same query. One answers in 34 ms, the other in 407 ms. The only difference is the order in which the rows were written. The experiment We made an orders table with two years of random dates and wrote it twice: once as it came, once sorted by date. You need Python and pip install duckdb . import duckdb con = duckdb . connect ( ) con . execute ( """ CREATE TABLE orders AS SELECT i AS order_id, DATE '2024-01-01' + CAST(floor(random() * 730) AS INT) AS order_date, CAST(floor(random() * 100000) AS INT) AS customer_id, round(random() * 500,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/classifyre/same-parquet-data-same-query-34-ms-or-407-ms-54ig

## Related notes
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-12-30-opening-a-15-gb-sql-dump-without-an-editor-dying]]
- [[2026-11-04-sql-window-functions-clicked-when-i-stopped-collapsing-rows]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]

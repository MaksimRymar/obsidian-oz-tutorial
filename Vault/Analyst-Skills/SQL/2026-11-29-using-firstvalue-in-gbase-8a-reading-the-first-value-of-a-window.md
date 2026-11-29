---
title: 'Using first_value in GBase 8a: Reading the First Value of a Window'
date: '2026-11-29'
source: https://dev.to/michaelfv/using-firstvalue-in-gbase-8a-reading-the-first-value-of-a-window-dlk
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-05-29-one-practical-sql-trigger-example-you-can-actually-use]]'
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
- '[[2026-07-01-10-sql-window-functions-that-separate-junior-from-senior-developers]]'
status: unread
---

> **TL;DR:** first_value in the China-domestically developed GBase 8a MPP database from GBASE returns the first value of each window, similar to the row where row_number() equals 1. This post covers the syntax and a set of runnable e…

## What’s new and why it matters
first_value in the China-domestically developed GBase 8a MPP database from GBASE returns the first value of each window, similar to the row where row_number() equals 1. This post covers the syntax and a set of runnable examples. Syntax First_value ( XXX ) OVER ( [ PARTITION BY col_name1 , col_name2 , … ] ORDER BY col_name1 [ asc / desc ] , col_name2 [ asc / desc ] , … ) Notes Each window (or all rows as one window when PARTITION BY is omitted) is sorted on the given columns, then the first row up to the current row is returned. Without ORDER BY, the default order is used. The argument can be a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/using-firstvalue-in-gbase-8a-reading-the-first-value-of-a-window-dlk

## Related notes
- [[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-05-29-one-practical-sql-trigger-example-you-can-actually-use]]
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]
- [[2026-07-01-10-sql-window-functions-that-separate-junior-from-senior-developers]]

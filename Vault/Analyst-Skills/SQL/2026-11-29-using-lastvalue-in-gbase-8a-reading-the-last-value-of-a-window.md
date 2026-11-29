---
title: 'Using last_value in GBase 8a: Reading the Last Value of a Window'
date: '2026-11-29'
source: https://dev.to/michaelfv/using-lastvalue-in-gbase-8a-reading-the-last-value-of-a-window-bp4
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-29-using-firstvalue-in-gbase-8a-reading-the-first-value-of-a-window]]'
- '[[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]'
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
- '[[2026-08-04-sqlazymerge-multiple-tables-into-single-rows-by-common-id]]'
- '[[2026-09-09-sql-joins]]'
- '[[2026-10-17-joins-in-sql]]'
status: unread
---

> **TL;DR:** last_value in the China-domestically developed GBase 8a MPP database from GBASE is the counterpart of first_value: it returns the last value of each window, taken up to the current row. This post covers the syntax and a…

## What’s new and why it matters
last_value in the China-domestically developed GBase 8a MPP database from GBASE is the counterpart of first_value: it returns the last value of each window, taken up to the current row. This post covers the syntax and a set of runnable examples. Syntax last_value ( XXX ) OVER ( [ PARTITION BY col_name1 , col_name2 , … ] ORDER BY col_name1 [ asc / desc ] , col_name2 [ asc / desc ] , … ) Notes Each window (or all rows as one window when PARTITION BY is omitted) is sorted on the given columns, then the last row up to the current row is returned. Without ORDER BY, the default order is used. The ar…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/using-lastvalue-in-gbase-8a-reading-the-last-value-of-a-window-bp4

## Related notes
- [[2026-11-29-using-firstvalue-in-gbase-8a-reading-the-first-value-of-a-window]]
- [[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]
- [[2026-08-04-sqlazymerge-multiple-tables-into-single-rows-by-common-id]]
- [[2026-09-09-sql-joins]]
- [[2026-10-17-joins-in-sql]]

---
title: We read a masked salary with 19 WHERE clauses
date: '2027-01-02'
source: https://dev.to/classifyre/we-read-a-masked-salary-with-19-where-clauses-4bea
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-09-13-recursive-ctes-how-sql-secretly-learned-to-loop]]'
- '[[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]'
- '[[2027-01-02-9-places-where-spark-sql-is-not-like-the-sql-you-know]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
status: unread
---

> **TL;DR:** An analyst may see who works here, but not what they earn. So the salary column is masked: name | salary Cleo | **** It took 19 queries to get Cleo's exact salary out of that table. No exploit, only WHERE . The leak Many…

## What’s new and why it matters
An analyst may see who works here, but not what they earn. So the salary column is masked: name | salary Cleo | **** It took 19 queries to get Cleo's exact salary out of that table. No exploit, only WHERE . The leak Many tools mask at the very end: the query runs on the real data, and the result is cleaned up before it is shown. A proxy does it that way, and so does an application that replaces values before it draws the table. In short: import duckdb con = duckdb . connect ( ) con . execute ( "CREATE TABLE staff (name TEXT, salary INT)" ) con . execute ( "INSERT INTO staff VALUES ('Ana', 8125…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/classifyre/we-read-a-masked-salary-with-19-where-clauses-4bea

## Related notes
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-09-13-recursive-ctes-how-sql-secretly-learned-to-loop]]
- [[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]
- [[2027-01-02-9-places-where-spark-sql-is-not-like-the-sql-you-know]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]

---
title: The LEFT JOIN Gotcha That Quietly Drops Rows (and a Simple Mental Model for
  SQL JOINs)
date: '2026-12-28'
source: https://dev.to/mjlynch123/the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins-ghm
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-11-23-sql-joins-one-table-at-a-time]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
status: unread
---

> **TL;DR:** A LEFT JOIN is supposed to keep every row from the left table, so it can be surprising when a query that starts with LEFT JOIN comes back with fewer rows than you expected. Most of the time, the cause is one small line i…

## What’s new and why it matters
A LEFT JOIN is supposed to keep every row from the left table, so it can be surprising when a query that starts with LEFT JOIN comes back with fewer rows than you expected. Most of the time, the cause is one small line in the WHERE clause, and once you see why, JOINs start to feel a lot more predictable. Here's the mental model that makes it click, plus a few related gotchas worth knowing. The setup: two tiny tables CREATE TABLE customers ( id INTEGER PRIMARY KEY , name TEXT ) ; CREATE TABLE orders ( id INTEGER PRIMARY KEY , customer_id INTEGER , total INTEGER , status TEXT ) ; INSERT INTO cus…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mjlynch123/the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins-ghm

## Related notes
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-11-23-sql-joins-one-table-at-a-time]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]

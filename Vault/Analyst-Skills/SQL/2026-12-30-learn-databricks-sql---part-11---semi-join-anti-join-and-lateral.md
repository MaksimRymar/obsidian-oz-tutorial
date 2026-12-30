---
title: Learn Databricks SQL - Part 11 - SEMI JOIN, ANTI JOIN and LATERAL
date: '2026-12-30'
source: https://dev.to/stefanko-ch/learn-databricks-sql-part-11-semi-join-anti-join-and-lateral-3jph
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tableau'
- '#tool'
related:
- '[[2026-12-29-learn-databricks-sql---part-10---join-inner-left-right-full-cross]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** Which customers have rented a bike, and which haven't? Neither question asks for anything about the rentals. They only ask whether there are any: The joins in part 10 put columns from two tables next to each other. SEMI…

## What’s new and why it matters
Which customers have rented a bike, and which haven't? Neither question asks for anything about the rentals. They only ask whether there are any: The joins in part 10 put columns from two tables next to each other. SEMI JOIN and ANTI JOIN don't: they use the second table only to decide which rows of the first one stay. The third topic, LATERAL , runs a subquery for every row, for questions like "the last two rentals of each customer". Every query on the bike rental ran on a Databricks SQL warehouse, and every result table is what came back. The short version . . . FROM a LEFT SEMI JOIN b ON a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/stefanko-ch/learn-databricks-sql-part-11-semi-join-anti-join-and-lateral-3jph

## Related notes
- [[2026-12-29-learn-databricks-sql---part-10---join-inner-left-right-full-cross]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

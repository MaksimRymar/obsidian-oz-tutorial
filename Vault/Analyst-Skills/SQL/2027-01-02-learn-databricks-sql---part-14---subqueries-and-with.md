---
title: Learn Databricks SQL - Part 14 - Subqueries and WITH
date: '2027-01-02'
source: https://dev.to/stefanko-ch/learn-databricks-sql-part-14-subqueries-and-with-1ei5
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-29-learn-databricks-sql---part-10---join-inner-left-right-full-cross]]'
- '[[2026-12-30-learn-databricks-sql---part-11---semi-join-anti-join-and-lateral]]'
- '[[2027-01-02-9-places-where-spark-sql-is-not-like-the-sql-you-know]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-11-30-how-sql-joins-work-inner-left-right-full]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
status: unread
---

> **TL;DR:** Which customers bring in more than the average customer? That takes three steps: the revenue per customer, the average of it, and then the comparison. A plain GROUP BY only does the first step, and each of the others nee…

## What’s new and why it matters
Which customers bring in more than the average customer? That takes three steps: the revenue per customer, the average of it, and then the comparison. A plain GROUP BY only does the first step, and each of the others needs the result of the one before. This part shows two ways to use the result of one query in another: write one inside the other, or give each one a name with WITH . Every query on the bike rental ran on a Databricks SQL warehouse, and every result table is what came back. The short version WHERE x > ( SELECT avg ( x ) FROM t ) -- as a value: one column, at most one row WHERE id…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/stefanko-ch/learn-databricks-sql-part-14-subqueries-and-with-1ei5

## Related notes
- [[2026-12-29-learn-databricks-sql---part-10---join-inner-left-right-full-cross]]
- [[2026-12-30-learn-databricks-sql---part-11---semi-join-anti-join-and-lateral]]
- [[2027-01-02-9-places-where-spark-sql-is-not-like-the-sql-you-know]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-11-30-how-sql-joins-work-inner-left-right-full]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]

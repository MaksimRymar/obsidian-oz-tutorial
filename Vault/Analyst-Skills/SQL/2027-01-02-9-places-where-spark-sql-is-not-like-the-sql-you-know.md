---
title: 9 places where Spark SQL is not like the SQL you know
date: '2027-01-02'
source: https://dev.to/k_hunnurjirao_7ea28e971f/9-places-where-spark-sql-is-not-like-the-sql-you-know-12ac
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tableau'
- '#tool'
related:
- '[[2026-12-21-sql-window-functions-for-beginners-rank-running-total-and-growth]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-12-31-your-latest-row-query-picked-the-first-run-of-the-day-in-188-of-400-accounts-ties-frames-and-nulls-in-sql-window-functio]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
status: unread
---

> **TL;DR:** Most of the SQL you know works in Spark. These 9 things do not, or they work in another way, and some of them give a wrong answer without an error. Every query below was run in Apache Spark 4.2. The tables are small prac…

## What’s new and why it matters
Most of the SQL you know works in Spark. These 9 things do not, or they work in another way, and some of them give a wrong answer without an error. Every query below was run in Apache Spark 4.2. The tables are small practice tables, so only the answers are shown here. 1. Split one cell into rows Spark uses LATERAL VIEW with explode(). split() makes an array from the text, explode() makes one row for each item, and the words after AS name the new column. In PostgreSQL you would use unnest(string_to_array(tags, ',')). SELECT ticket_id , trim ( part ) AS tag FROM tickets LATERAL VIEW explode ( sp…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/k_hunnurjirao_7ea28e971f/9-places-where-spark-sql-is-not-like-the-sql-you-know-12ac

## Related notes
- [[2026-12-21-sql-window-functions-for-beginners-rank-running-total-and-growth]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-12-31-your-latest-row-query-picked-the-first-run-of-the-day-in-188-of-400-accounts-ties-frames-and-nulls-in-sql-window-functio]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]

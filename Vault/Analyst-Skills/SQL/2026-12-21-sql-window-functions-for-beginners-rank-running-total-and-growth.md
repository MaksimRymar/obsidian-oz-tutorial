---
title: 'SQL Window Functions for Beginners: Rank, Running Total and Growth'
date: '2026-12-21'
source: https://dev.to/mangesh_kawadesumago_d18/sql-window-functions-for-beginners-rank-running-total-and-growth-4nfn
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#career'
- '#python'
- '#sql'
- '#tableau'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-03-03-sql-joins-window-functions-the-skills-that-separate-analysts-from-beginners]]'
- '[[2026-10-17-joins-in-sql]]'
- '[[2026-11-04-sql-window-functions-clicked-when-i-stopped-collapsing-rows]]'
- '[[2026-04-29-aggregations-counting-summing-and-averaging-your-data]]'
status: unread
---

> **TL;DR:** GROUP BY answers questions like "what was the total revenue of each city?". But it collapses rows. Analysts often need more: "which city ranked first each month?", "what is the running total?", "how much did sales grow s…

## What’s new and why it matters
GROUP BY answers questions like "what was the total revenue of each city?". But it collapses rows. Analysts often need more: "which city ranked first each month?", "what is the running total?", "how much did sales grow since last month?". Window functions answer these without collapsing your rows, and they are a favourite topic in data analyst interviews. This tutorial uses one small table and four queries. It works in MySQL 8 or later, and also in SQLite 3.25 or later, so you can try it with any SQL tool you have. Step 1: Create the practice table The numbers below are made up for practice. T…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mangesh_kawadesumago_d18/sql-window-functions-for-beginners-rank-running-total-and-growth-4nfn

## Related notes
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-03-03-sql-joins-window-functions-the-skills-that-separate-analysts-from-beginners]]
- [[2026-10-17-joins-in-sql]]
- [[2026-11-04-sql-window-functions-clicked-when-i-stopped-collapsing-rows]]
- [[2026-04-29-aggregations-counting-summing-and-averaging-your-data]]

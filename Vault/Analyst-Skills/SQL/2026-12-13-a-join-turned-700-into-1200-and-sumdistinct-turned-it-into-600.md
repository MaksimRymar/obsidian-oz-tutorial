---
title: A JOIN turned 700 into 1,200, and SUM(DISTINCT) turned it into 600
date: '2026-12-13'
source: https://dev.to/autocatsol/a-join-turned-700-into-1200-and-sumdistinct-turned-it-into-600-4c18
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-04-pandas-merge-returned-more-rows-than-you-started-with-catch-duplicate-keys-with-validate]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
- '[[2026-11-19-5-sql-traps-that-sink-data-engineering-interviews-with-runnable-examples]]'
status: unread
---

> **TL;DR:** The revenue report was 1,200 and the finance sheet said 700. Both numbers came from the same five orders. The difference was a join to the line items, and the join did exactly what a join does: one order with three items…

## What’s new and why it matters
The revenue report was 1,200 and the finance sheet said 700. Both numbers came from the same five orders. The difference was a join to the line items, and the join did exactly what a join does: one order with three items became three rows, and the order total was counted three times. I rebuilt it with five customers, five orders and nine items in SQLite 3.46.1 through Python's module. The reference page is https://autocatsol.com/qa/sql-join-fanout-double-count.html and every figure below is from this container. The two correct totals SELECT SUM ( total ) FROM orders ; -- 700 SELECT customer_id…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/autocatsol/a-join-turned-700-into-1200-and-sumdistinct-turned-it-into-600-4c18

## Related notes
- [[2026-11-04-pandas-merge-returned-more-rows-than-you-started-with-catch-duplicate-keys-with-validate]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
- [[2026-11-19-5-sql-traps-that-sink-data-engineering-interviews-with-runnable-examples]]

---
title: 'Day 3/30: GROUP BY, HAVING and Conditional Aggregation'
date: '2027-01-01'
source: https://dev.to/dataailab/day-330-group-by-having-and-conditional-aggregation-2722
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#career'
- '#sql'
- '#tool'
related:
- '[[2026-12-31-day-230-joins-and-how-a-join-can-inflate-your-numbers]]'
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
status: unread
---

> **TL;DR:** By the Data & AI Lab team · 30 Days to Data Analyst Interview Ready · Day 3 of 30 (free) Day 2 was about joins and duplicated rows. Today is about summarizing: GROUP BY, the difference between WHERE and HAVING, and condi…

## What’s new and why it matters
By the Data & AI Lab team · 30 Days to Data Analyst Interview Ready · Day 3 of 30 (free) Day 2 was about joins and duplicated rows. Today is about summarizing: GROUP BY, the difference between WHERE and HAVING, and conditional aggregation, a pattern that turns many interview questions into one short query. The concept GROUP BY collapses rows that share the same values into one row per group, and aggregate functions such as COUNT , SUM and AVG summarize each group. WHERE vs HAVING. WHERE filters rows before grouping. HAVING filters groups after aggregation, so it can use aggregate results such…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dataailab/day-330-group-by-having-and-conditional-aggregation-2722

## Related notes
- [[2026-12-31-day-230-joins-and-how-a-join-can-inflate-your-numbers]]
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]

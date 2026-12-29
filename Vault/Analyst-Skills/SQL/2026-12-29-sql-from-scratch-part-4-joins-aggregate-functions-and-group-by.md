---
title: 'SQL From Scratch, Part 4: Joins, Aggregate Functions and GROUP BY'
date: '2026-12-29'
source: https://dev.to/im_nishant/sql-from-scratch-part-4-joins-aggregate-functions-and-group-by-28ff
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#career'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-09-15-sql-joins-explained]]'
status: unread
---

> **TL;DR:** Every query so far has used one table at a time. That's fine for exploring a table, but real questions rarely live in a single table. "Which customers haven't ordered anything?" needs customers and orders. "Who processed…

## What’s new and why it matters
Every query so far has used one table at a time. That's fine for exploring a table, but real questions rarely live in a single table. "Which customers haven't ordered anything?" needs customers and orders. "Who processed this order?" needs orders and employees. This part covers two big things. First, joins , which bring related tables together. Then aggregate functions and GROUP BY , which summarize data instead of listing it row by row. Both come up constantly in real SQL work, and both are heavily tested in interviews. Why Joins Exist In a relational database, information is deliberately spr…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/im_nishant/sql-from-scratch-part-4-joins-aggregate-functions-and-group-by-28ff

## Related notes
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-09-15-sql-joins-explained]]

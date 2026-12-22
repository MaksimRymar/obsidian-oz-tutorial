---
title: Why SQL counts one task when your project has none
date: '2026-12-22'
source: https://dev.to/spran1/why-sql-counts-one-task-when-your-project-has-none-2n2p
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-10-12-where-vs-having-in-sql-a-simple-way-to-understand-the-difference]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
status: unread
---

> **TL;DR:** The dashboard says the Billing project has one task. You open it and the list is empty. Both screens might be reading the same database. The difference is that the dashboard is counting a row from the join, not a task. I…

## What’s new and why it matters
The dashboard says the Billing project has one task. You open it and the list is empty. Both screens might be reading the same database. The difference is that the dashboard is counting a row from the join, not a task. If you're keeping projects with no tasks, use a LEFT JOIN . Then count a column that identifies a real task, such as its non-null primary key. COUNT(*) answers a different question: how many rows are in this group after the join? Start with two projects In this PostgreSQL example, Launch has two tasks. Billing has none. Run the setup in a test session. The tables are temporary,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/spran1/why-sql-counts-one-task-when-your-project-has-none-2n2p

## Related notes
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-10-12-where-vs-having-in-sql-a-simple-way-to-understand-the-difference]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]

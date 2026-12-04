---
title: 'Primary Key vs Foreign Key vs Unique vs Index: A SQL Cheat Sheet'
date: '2026-12-04'
source: https://dev.to/abdeldjalilchougui/primary-key-vs-foreign-key-vs-unique-vs-index-a-sql-cheat-sheet-2l74
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-03-05-learning-sql-join-and-window-functions]]'
- '[[2026-11-20-bigquery-vs-mysql-differences-and-when-to-use-each]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
status: unread
---

> **TL;DR:** When you design a table, four words keep coming up: primary key, foreign key, unique and index. They are often declared on the same columns and they sometimes create the same structures behind the scenes, so it is easy t…

## What’s new and why it matters
When you design a table, four words keep coming up: primary key, foreign key, unique and index. They are often declared on the same columns and they sometimes create the same structures behind the scenes, so it is easy to mix them up. They answer four different questions: Primary key : how do I identify one row? Foreign key : which row in another table does this row point to? Unique : which values must never appear twice? Index : how do I find rows fast? The first three are constraints : rules the database enforces on your data. The fourth is a performance structure : it changes speed, not wha…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/abdeldjalilchougui/primary-key-vs-foreign-key-vs-unique-vs-index-a-sql-cheat-sheet-2l74

## Related notes
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-03-05-learning-sql-join-and-window-functions]]
- [[2026-11-20-bigquery-vs-mysql-differences-and-when-to-use-each]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]

---
title: 'NOT IN over one NULL returns nothing: nine comparisons, one unknown'
date: '2026-12-17'
source: https://dev.to/autocatsol/not-in-over-one-null-returns-nothing-nine-comparisons-one-unknown-59c5
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
status: unread
---

> **TL;DR:** A query returned zero rows. The subquery had no row equal to 2 or 3, so two rows should have survived, and neither did. The cause was one NULL in a column of two, and the mechanism is worth understanding properly, becaus…

## What’s new and why it matters
A query returned zero rows. The subquery had no row equal to 2 or 3, so two rows should have survived, and neither did. The cause was one NULL in a column of two, and the mechanism is worth understanding properly, because the empty result looks exactly like a table where every row matched. The measurement Four statements, one database, one SQLite build. t holds 1, 2 and 3; bad holds 1 and NULL. SELECT id FROM t WHERE id NOT IN ( 1 , 2 ) ; -- 3 SELECT id FROM t WHERE id NOT IN ( 1 , 2 , NULL ) ; -- (no rows) SELECT id FROM t WHERE id NOT IN ( SELECT id FROM bad ) ; -- (no rows) SELECT id FROM t…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/autocatsol/not-in-over-one-null-returns-nothing-nine-comparisons-one-unknown-59c5

## Related notes
- [[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]

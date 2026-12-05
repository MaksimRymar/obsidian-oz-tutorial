---
title: NOT IN With a NULL in the List Returns No Rows
date: '2026-12-05'
source: https://medium.com/@mizcausevic/not-in-with-a-null-in-the-list-returns-no-rows-b2610a3e3b2b?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-05-21-sql-semi-joins-with-match-checks]]'
- '[[2026-02-25-the-not-in-null-trap-why-your-sql-query-returns-no-rows]]'
- '[[2026-11-28-databricks-is-changing-one-null-rule-in-january-your-exclusion-filters-will-notice]]'
- '[[2026-11-03-using-claude-to-write-postgres-queries-4-null-traps-that-return-wrong-answers-without-an-error]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-11-03-sqls-hidden-query-execution-order]]'
status: unread
---

> **TL;DR:** A 3 row table, one NULL, and NOT IN with a NULL in the list matched 0 rows. The NOT EXISTS rewrite matched 2. Continue reading on Medium »

## What’s new and why it matters
A 3 row table, one NULL, and NOT IN with a NULL in the list matched 0 rows. The NOT EXISTS rewrite matched 2. Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@mizcausevic/not-in-with-a-null-in-the-list-returns-no-rows-b2610a3e3b2b?source=rss------sql-5

## Related notes
- [[2026-05-21-sql-semi-joins-with-match-checks]]
- [[2026-02-25-the-not-in-null-trap-why-your-sql-query-returns-no-rows]]
- [[2026-11-28-databricks-is-changing-one-null-rule-in-january-your-exclusion-filters-will-notice]]
- [[2026-11-03-using-claude-to-write-postgres-queries-4-null-traps-that-return-wrong-answers-without-an-error]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-11-03-sqls-hidden-query-execution-order]]

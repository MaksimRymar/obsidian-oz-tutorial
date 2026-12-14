---
title: 5 SQL NULL gotchas that quietly break your queries
date: '2026-12-13'
source: https://dev.to/purffle_stores_f14229692b/5-sql-null-gotchas-that-quietly-break-your-queries-1nd4
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
related:
- '[[2026-03-08-understanding-group-by-in-sql]]'
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
- '[[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-06-02-5-sql-queries-developers-always-have-to-look-up-with-copy-paste-answers]]'
- '[[2026-10-27-why-sql-not-in-returns-no-rows-when-the-column-has-null]]'
status: unread
---

> **TL;DR:** NULL in SQL does not mean zero or empty. It means "unknown", and almost every bug around it comes from forgetting that. Here are five that show up in real code. 1. = NULL never matches SELECT * FROM users WHERE phone = N…

## What’s new and why it matters
NULL in SQL does not mean zero or empty. It means "unknown", and almost every bug around it comes from forgetting that. Here are five that show up in real code. 1. = NULL never matches SELECT * FROM users WHERE phone = NULL ; -- returns nothing, always SELECT * FROM users WHERE phone IS NULL ; -- what you meant Any comparison with NULL gives UNKNOWN, not TRUE, so the row is filtered out. 2. NOT IN with a NULL returns zero rows SELECT * FROM orders WHERE customer_id NOT IN ( SELECT id FROM blocked_customers ) ; If blocked_customers.id contains even one NULL, this returns nothing. x NOT IN (1, N…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/purffle_stores_f14229692b/5-sql-null-gotchas-that-quietly-break-your-queries-1nd4

## Related notes
- [[2026-03-08-understanding-group-by-in-sql]]
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]
- [[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-06-02-5-sql-queries-developers-always-have-to-look-up-with-copy-paste-answers]]
- [[2026-10-27-why-sql-not-in-returns-no-rows-when-the-column-has-null]]

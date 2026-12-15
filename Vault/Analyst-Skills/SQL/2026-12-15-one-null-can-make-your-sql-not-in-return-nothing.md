---
title: One NULL Can Make Your SQL NOT IN Return Nothing
date: '2026-12-15'
source: https://dev.to/systemcraftdev/one-null-can-make-your-sql-not-in-return-nothing-4hif
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]'
- '[[2026-10-24-how-to-find-missing-ids-between-two-lists-and-get-the-sql-for-free]]'
- '[[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-12-13-5-sql-null-gotchas-that-quietly-break-your-queries]]'
status: unread
---

> **TL;DR:** Your NOT IN query worked yesterday and returns zero rows today. Nothing is broken: one NULL in the list changes the answer. Here's why, and the safe fix. Adapted from the SQL Essentials Companion Guide . You want to find…

## What’s new and why it matters
Your NOT IN query worked yesterday and returns zero rows today. Nothing is broken: one NULL in the list changes the answer. Here's why, and the safe fix. Adapted from the SQL Essentials Companion Guide . You want to find customers who have never placed an order. The query is short and obviously correct: SELECT name FROM customers WHERE id NOT IN ( SELECT customer_id FROM orders ) ; It works. It returns Cy, the one customer with no orders. You ship it and move on. A few weeks later someone reports that the same report is empty. Customers with no orders certainly exist, and nobody changed the qu…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/systemcraftdev/one-null-can-make-your-sql-not-in-return-nothing-4hif

## Related notes
- [[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]
- [[2026-10-24-how-to-find-missing-ids-between-two-lists-and-get-the-sql-for-free]]
- [[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-12-13-5-sql-null-gotchas-that-quietly-break-your-queries]]

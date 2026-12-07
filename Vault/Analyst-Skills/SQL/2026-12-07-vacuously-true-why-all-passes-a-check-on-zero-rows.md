---
title: 'Vacuously true: why all() passes a check on zero rows'
date: '2026-12-07'
source: https://dev.to/thisismairaj/vacuously-true-why-all-passes-a-check-on-zero-rows-22i
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
status: unread
---

> **TL;DR:** "Every payment in today's load has a positive amount." If today's load is empty, that sentence is true. Logicians call it vacuously true : a claim about every member of an empty set can't be broken, because there is noth…

## What’s new and why it matters
"Every payment in today's load has a positive amount." If today's load is empty, that sentence is true. Logicians call it vacuously true : a claim about every member of an empty set can't be broken, because there is nothing to break it. Code agrees. I ran the same check four ways on zero rows: python all(r['amount'] > 0 for r in rows) -> True duckdb select bool_and(amount > 0) from payments -> None duckdb select count(*) filter (where amount <= 0) = 0 from payments -> True node [].every(r => r.amount > 0) -> true (Python 3.12, DuckDB 2.0.1, Node 24, on an empty payments table and an empty list…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/thisismairaj/vacuously-true-why-all-passes-a-check-on-zero-rows-22i

## Related notes
- [[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]

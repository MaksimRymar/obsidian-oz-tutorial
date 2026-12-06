---
title: Modelling stock transfers between warehouses so your totals never drift
date: '2026-12-06'
source: https://dev.to/rbterp/modelling-stock-transfers-between-warehouses-so-your-totals-never-drift-5g1a
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
- '[[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]'
status: unread
---

> **TL;DR:** When a business opens a second branch, inventory code that worked fine for one shop starts producing strange numbers. Sales look higher than they are, purchases look higher than they are, and stock "goes missing" at one…

## What’s new and why it matters
When a business opens a second branch, inventory code that worked fine for one shop starts producing strange numbers. Sales look higher than they are, purchases look higher than they are, and stock "goes missing" at one location while the other has extra. Almost always the cause is the same: goods moved between locations were recorded as a sale at one place and a purchase at the other. Here is a small, boring model that avoids that, from building inventory for RBTERP, our accounting software for Pakistani businesses. Rule 1: stock lives at a location, never in a global total The current quanti…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/rbterp/modelling-stock-transfers-between-warehouses-so-your-totals-never-drift-5g1a

## Related notes
- [[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
- [[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]

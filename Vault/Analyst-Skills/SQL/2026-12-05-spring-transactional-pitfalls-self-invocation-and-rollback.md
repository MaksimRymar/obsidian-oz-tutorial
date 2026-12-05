---
title: 'Spring Transactional pitfalls: self-invocation and rollback'
date: '2026-12-05'
source: https://dev.to/duong_vu_849ad2e23c665cff/spring-transactional-pitfalls-self-invocation-and-rollback-5ckj
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-11-06-the-jpa-field-that-turns-a-silent-lost-update-into-a-409]]'
- '[[2026-08-26-the-postgres-insert-that-fails-right-after-a-successful-load]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]'
status: unread
---

> **TL;DR:** Originally published at Shipped Code . You put @Transactional on a service method, an exception is thrown halfway through, and the first row is still in the database. Usually one of 2 things happened. The call never went…

## What’s new and why it matters
Originally published at Shipped Code . You put @Transactional on a service method, an exception is thrown halfway through, and the first row is still in the database. Usually one of 2 things happened. The call never went through Spring's proxy, so there was no transaction at all, or the exception was a checked one, which commits by default. Most of the other pitfalls come from propagation. An inner REQUIRED method that fails dooms the whole outer transaction, while REQUIRES_NEW commits on its own. Pitfall Symptom Fix Self-invocation ( this.place() ) No transaction, rows saved before the except…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/duong_vu_849ad2e23c665cff/spring-transactional-pitfalls-self-invocation-and-rollback-5ckj

## Related notes
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-11-06-the-jpa-field-that-turns-a-silent-lost-update-into-a-409]]
- [[2026-08-26-the-postgres-insert-that-fails-right-after-a-successful-load]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]

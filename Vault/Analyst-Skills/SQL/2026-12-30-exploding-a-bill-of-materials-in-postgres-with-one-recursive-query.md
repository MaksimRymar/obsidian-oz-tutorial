---
title: Exploding a bill of materials in Postgres with one recursive query
date: '2026-12-30'
source: https://dev.to/witscode/exploding-a-bill-of-materials-in-postgres-with-one-recursive-query-30op
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tableau'
- '#tool'
related:
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-08-27-i-gave-an-llm-the-keys-to-a-multi-tenant-database]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
status: unread
---

> **TL;DR:** A bill of materials (BOM) is a tree: a product is made of parts, and some of those parts are made of other parts. The question people ask of it sounds small. If we build 500 of these, how much of everything do we need? P…

## What’s new and why it matters
A bill of materials (BOM) is a tree: a product is made of parts, and some of those parts are made of other parts. The question people ask of it sounds small. If we build 500 of these, how much of everything do we need? Postgres can answer that with one recursive query. This post builds it, checks it against a published example, and covers the two bugs that catch most first attempts: parts used in more than one place, and parts that end up containing themselves. Everything here was run on Postgres 19. The CYCLE clause near the end needs Postgres 14 or later. The rest works on older versions too…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/witscode/exploding-a-bill-of-materials-in-postgres-with-one-recursive-query-30op

## Related notes
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-08-27-i-gave-an-llm-the-keys-to-a-multi-tenant-database]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]

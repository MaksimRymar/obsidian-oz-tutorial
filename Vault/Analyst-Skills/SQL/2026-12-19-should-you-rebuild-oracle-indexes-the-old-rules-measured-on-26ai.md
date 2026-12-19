---
title: Should You Rebuild Oracle Indexes? The Old Rules, Measured on 26ai
date: '2026-12-19'
source: https://dev.to/uptimearchitect/should-you-rebuild-oracle-indexes-the-old-rules-measured-on-26ai-lg3
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-09-28-i-kept-hitting-supabase-errors-so-i-built-a-scanner-for-the-legacy-api-key-deprecation-published-false]]'
- '[[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
status: unread
---

> **TL;DR:** Every DBA has met the weekend job that rebuilds every index in the database, and most have met the rules behind it: rebuild when more than 20% of the leaf rows are deleted, rebuild when the height is over 3, and check bo…

## What’s new and why it matters
Every DBA has met the weekend job that rebuilds every index in the database, and most have met the rules behind it: rebuild when more than 20% of the leaf rows are deleted, rebuild when the height is over 3, and check both with ANALYZE INDEX ... VALIDATE STRUCTURE . Those rules go back decades. B-tree indexes in Oracle have reused the space of deleted entries for just as long. I built a lab on Oracle AI Database 26ai Free (23.26.3) to measure what the rules predict. Two identical tables, 1,000,000 rows each, with an index that grew the way an OLTP index grows. I deleted half the rows from both…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/uptimearchitect/should-you-rebuild-oracle-indexes-the-old-rules-measured-on-26ai-lg3

## Related notes
- [[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-09-28-i-kept-hitting-supabase-errors-so-i-built-a-scanner-for-the-legacy-api-key-deprecation-published-false]]
- [[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]

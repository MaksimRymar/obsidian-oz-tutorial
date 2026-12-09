---
title: Increasing Decimal Precision After Arithmetic in GBase 8a
date: '2026-12-09'
source: https://dev.to/michaelfv/increasing-decimal-precision-after-arithmetic-in-gbase-8a-95g
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-28-which-column-types-can-be-a-hash-distribution-key-in-gbase-8a]]'
- '[[2026-12-03-datepart-and-extract-in-gbase-8a-every-type-and-its-result]]'
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
status: unread
---

> **TL;DR:** By default arithmetic in the China-domestically developed GBase 8a MPP database from GBASE returns 4 decimal places. Higher precision needs a decimal type with an explicit scale, or a function that sets the scale as its…

## What’s new and why it matters
By default arithmetic in the China-domestically developed GBase 8a MPP database from GBASE returns 4 decimal places. Higher precision needs a decimal type with an explicit scale, or a function that sets the scale as its second argument. The Default Behaviour Two numbers divided keep only 4 decimals: gbase> select 1/1024000; +-----------+ | 1/1024000 | +-----------+ | 0.0000 | +-----------+ 1 row in set (Elapsed: 00:00:00.01) Casting to decimal with an Explicit Scale Casting the numerator to decimal(60,10) raises the precision. Note that 10 is specified but 14 decimals come back: GBase adds 4 e…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/increasing-decimal-precision-after-arithmetic-in-gbase-8a-95g

## Related notes
- [[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-28-which-column-types-can-be-a-hash-distribution-key-in-gbase-8a]]
- [[2026-12-03-datepart-and-extract-in-gbase-8a-every-type-and-its-result]]
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]

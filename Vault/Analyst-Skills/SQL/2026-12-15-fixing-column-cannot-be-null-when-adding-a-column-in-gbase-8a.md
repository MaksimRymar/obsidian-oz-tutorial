---
title: Fixing "Column cannot be null" When Adding a Column in GBase 8a
date: '2026-12-15'
source: https://dev.to/michaelfv/fixing-column-cannot-be-null-when-adding-a-column-in-gbase-8a-1fb8
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-11-28-which-column-types-can-be-a-hash-distribution-key-in-gbase-8a]]'
- '[[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]'
- '[[2026-12-09-increasing-decimal-precision-after-arithmetic-in-gbase-8a]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
- '[[2026-07-31-oracle-ora-01758-error-causes-and-solutions-complete-guide]]'
- '[[2026-08-27-postgresql-alter]]'
status: unread
---

> **TL;DR:** The China-domestically developed GBase 8a MPP database from GBASE supports adding new columns. When the new column is declared not null , a default value must be supplied as well; otherwise the statement fails with Colum…

## What’s new and why it matters
The China-domestically developed GBase 8a MPP database from GBASE supports adding new columns. When the new column is declared not null , a default value must be supplied as well; otherwise the statement fails with Column cannot be null or doesn't have a default value . The Error gbase > desc t1 ; +-------+---------------+------+-----+---------+-------+ | Field | Type | Null | Key | Default | Extra | +-------+---------------+------+-----+---------+-------+ | id | bigint ( 20 ) | YES | | NULL | | | num | decimal ( 20,0 ) | YES | | NULL | | +-------+---------------+------+-----+---------+-------…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/fixing-column-cannot-be-null-when-adding-a-column-in-gbase-8a-1fb8

## Related notes
- [[2026-11-28-which-column-types-can-be-a-hash-distribution-key-in-gbase-8a]]
- [[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]
- [[2026-12-09-increasing-decimal-precision-after-arithmetic-in-gbase-8a]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]
- [[2026-07-31-oracle-ora-01758-error-causes-and-solutions-complete-guide]]
- [[2026-08-27-postgresql-alter]]

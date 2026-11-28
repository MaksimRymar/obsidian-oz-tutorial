---
title: Which Column Types Can Be a Hash Distribution Key in GBase 8a?
date: '2026-11-28'
source: https://dev.to/michaelfv/which-column-types-can-be-a-hash-distribution-key-in-gbase-8a-35n4
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-09-02-deriving-data-quality-rules-from-the-schema-what-the-metadata-already-knows]]'
- '[[2026-03-26-create-tables]]'
- '[[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]'
- '[[2026-07-21-from-tables-to-insights-a-beginners-journey-into-sql]]'
- '[[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]'
status: unread
---

> **TL;DR:** When creating a table in the China-domestically developed GBase 8a MPP database from GBASE, the hash distribution column accepts integer ( int , bigint ), character ( varchar ) and decimal types. This post verifies that…

## What’s new and why it matters
When creating a table in the China-domestically developed GBase 8a MPP database from GBASE, the hash distribution column accepts integer ( int , bigint ), character ( varchar ) and decimal types. This post verifies that on two builds, 8.6.2.43-R35.5 and 9.5.3.28.18 , with every statement run from the gbase client. Integer distribution columns In principle, stick to int and bigint . smallint and tinyint are accepted by the parser without an error, but they are not recommended for production based on field experience. int gbase > create table td_int ( id int , name varchar ( 100 ) ) distributed…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/which-column-types-can-be-a-hash-distribution-key-in-gbase-8a-35n4

## Related notes
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-09-02-deriving-data-quality-rules-from-the-schema-what-the-metadata-already-knows]]
- [[2026-03-26-create-tables]]
- [[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]
- [[2026-07-21-from-tables-to-insights-a-beginners-journey-into-sql]]
- [[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]

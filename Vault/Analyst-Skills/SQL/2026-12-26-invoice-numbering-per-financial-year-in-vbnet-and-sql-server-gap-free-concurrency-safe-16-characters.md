---
title: 'Invoice Numbering per Financial Year in VB.NET and SQL Server: Gap-Free, Concurrency-Safe,
  16 Characters'
date: '2026-12-26'
source: https://dev.to/solverteam_2bfcd15809a73c/invoice-numbering-per-financial-year-in-vbnet-and-sql-server-gap-free-concurrency-safe-16-1nd7
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]'
- '[[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]'
- '[[2026-11-11-exchange-rates-api-data-in-a-database-schema-indexes-and-as-of-queries]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** GST invoice numbers must be unique within a financial year, run in a consecutive series, and stay within 16 characters (letters, digits, - and / ). Most Indian billing apps also restart the series on 1 April, with the ye…

## What’s new and why it matters
GST invoice numbers must be unique within a financial year, run in a consecutive series, and stay within 16 characters (letters, digits, - and / ). Most Indian billing apps also restart the series on 1 April, with the year in the number: INV/26-27/00042 . Here is a way to generate those safely when several counters bill at once. The counter table One row per series per financial year. The row is the lock. CREATE TABLE dbo . InvoiceSeries ( SeriesCode varchar ( 10 ) NOT NULL , -- e.g. 'INV', 'CN' for credit notes FinYear char ( 5 ) NOT NULL , -- e.g. '26-27' LastNo int NOT NULL CONSTRAINT DF_In…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/solverteam_2bfcd15809a73c/invoice-numbering-per-financial-year-in-vbnet-and-sql-server-gap-free-concurrency-safe-16-1nd7

## Related notes
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]
- [[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]
- [[2026-11-11-exchange-rates-api-data-in-a-database-schema-indexes-and-as-of-queries]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

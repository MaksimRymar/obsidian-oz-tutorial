---
title: 'PostgreSQL 25P02 current transaction is aborted: why one bad row wipes out
  the rows that already succeeded'
date: '2026-12-15'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/postgresql-25p02-current-transaction-is-aborted-why-one-bad-row-wipes-out-the-rows-that-already-2e69
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-07-postgresql-23505-duplicate-key-right-after-a-data-migration-your-serial-sequence-is-behind]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-30-the-join-that-silently-double-counts-your-revenue-reproduce-it-in-postgres-fix-it-3-ways]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
status: unread
---

> **TL;DR:** You load rows one by one from a staging table, and the log fills with ERROR: 25P02: current transaction is aborted, commands ignored until end of transaction block . Worse, the rows that were inserted before the error ar…

## What’s new and why it matters
You load rows one by one from a staging table, and the log fills with ERROR: 25P02: current transaction is aborted, commands ignored until end of transaction block . Worse, the rows that were inserted before the error are gone too. The reason: once any statement inside a transaction fails, PostgreSQL marks the whole transaction as aborted. Reproduced on PostgreSQL 17.12 (Docker postgres:17 ). Every output below is real psql output ( psql -v VERBOSITY=verbose ). Setup CREATE TABLE products ( sku text PRIMARY KEY , price numeric NOT NULL ) ; CREATE TABLE staging ( sku text , price numeric ) ; IN…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/postgresql-25p02-current-transaction-is-aborted-why-one-bad-row-wipes-out-the-rows-that-already-2e69

## Related notes
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-07-postgresql-23505-duplicate-key-right-after-a-data-migration-your-serial-sequence-is-behind]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-30-the-join-that-silently-double-counts-your-revenue-reproduce-it-in-postgres-fix-it-3-ways]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]

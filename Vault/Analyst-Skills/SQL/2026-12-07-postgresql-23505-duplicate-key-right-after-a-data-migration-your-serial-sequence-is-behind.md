---
title: PostgreSQL 23505 duplicate key right after a data migration? Your serial sequence
  is behind
date: '2026-12-07'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/postgresql-23505-duplicate-key-right-after-a-data-migration-your-serial-sequence-is-behind-1m1m
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-08-26-the-postgres-insert-that-fails-right-after-a-successful-load]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-10-08-your-postgres-id-columns-will-run-out-of-numbers-heres-a-10-second-check-and-the-trap-that-hides-it]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-06-21-postgresql-23505-error-causes-and-solutions-complete-guide]]'
status: unread
---

> **TL;DR:** You migrated rows from an old system with their original ids, and the very next normal INSERT from the app fails with duplicate key value violates unique constraint "orders_pkey" . A very common reason right after a migr…

## What’s new and why it matters
You migrated rows from an old system with their original ids, and the very next normal INSERT from the app fails with duplicate key value violates unique constraint "orders_pkey" . A very common reason right after a migration: the id column's sequence still starts at 1 . I reproduced it on PostgreSQL 17 and went from the check to the fix. All output below is real psql output ( \set VERBOSITY verbose ). Setup: migrate 10 rows with explicit ids CREATE TABLE orders ( id serial PRIMARY KEY , item text ) ; -- migrated rows keep their old ids INSERT INTO orders ( id , item ) SELECT g , 'imported-' |…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/postgresql-23505-duplicate-key-right-after-a-data-migration-your-serial-sequence-is-behind-1m1m

## Related notes
- [[2026-08-26-the-postgres-insert-that-fails-right-after-a-successful-load]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-10-08-your-postgres-id-columns-will-run-out-of-numbers-heres-a-10-second-check-and-the-trap-that-hides-it]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-06-21-postgresql-23505-error-causes-and-solutions-complete-guide]]

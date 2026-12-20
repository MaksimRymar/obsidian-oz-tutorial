---
title: Did PostgreSQL roll back your CREATE TABLE? Test it with one failed INSERT
date: '2026-12-20'
source: https://dev.to/afsalpc/did-postgresql-roll-back-your-create-table-test-it-with-one-failed-insert-2dk9
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-10-17-logging-in-plsql-that-survives-rollback-and-4-mistakes-to-avoid]]'
- '[[2026-12-15-postgresql-25p02-current-transaction-is-aborted-why-one-bad-row-wipes-out-the-rows-that-already-succeeded]]'
- '[[2026-12-07-postgresql-23505-duplicate-key-right-after-a-data-migration-your-serial-sequence-is-behind]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-10-24-how-to-find-missing-ids-between-two-lists-and-get-the-sql-for-free]]'
- '[[2026-08-17-before-you-trust-minimax-h3-run-this-free-baseline-harness]]'
status: unread
---

> **TL;DR:** A migration creates a table. Its next statement tries to insert a missing employee name. PostgreSQL rejects the insert. You fix the name and rerun the file. Will the first statement now fail because the table already exi…

## What’s new and why it matters
A migration creates a table. Its next statement tries to insert a missing employee name. PostgreSQL rejects the insert. You fix the name and rerun the file. Will the first statement now fail because the table already exists? The answer depends on where your migration runner puts the transaction boundary. You can see the difference in one PostgreSQL session. Start with a clean session Open an interactive psql session against a disposable development database. Use a fresh connection with the default autocommit setting on, and keep it open for the whole exercise. The tables below are temporary an…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/afsalpc/did-postgresql-roll-back-your-create-table-test-it-with-one-failed-insert-2dk9

## Related notes
- [[2026-10-17-logging-in-plsql-that-survives-rollback-and-4-mistakes-to-avoid]]
- [[2026-12-15-postgresql-25p02-current-transaction-is-aborted-why-one-bad-row-wipes-out-the-rows-that-already-succeeded]]
- [[2026-12-07-postgresql-23505-duplicate-key-right-after-a-data-migration-your-serial-sequence-is-behind]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-10-24-how-to-find-missing-ids-between-two-lists-and-get-the-sql-for-free]]
- [[2026-08-17-before-you-trust-minimax-h3-run-this-free-baseline-harness]]

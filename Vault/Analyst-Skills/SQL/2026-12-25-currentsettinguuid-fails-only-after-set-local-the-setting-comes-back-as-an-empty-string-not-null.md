---
title: 'current_setting()::uuid fails only after SET LOCAL: the setting comes back
  as an empty string, not NULL'
date: '2026-12-25'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/currentsettinguuid-fails-only-after-set-local-the-setting-comes-back-as-an-empty-string-not-3oj9
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-12-15-postgresql-25p02-current-transaction-is-aborted-why-one-bad-row-wipes-out-the-rows-that-already-succeeded]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
status: unread
---

> **TL;DR:** A common multi-tenant setup passes the tenant id with SET LOCAL app.tenant_id and filters on current_setting('app.tenant_id', true)::uuid . The same query can work, and then fail with 22P02: invalid input syntax for type…

## What’s new and why it matters
A common multi-tenant setup passes the tenant id with SET LOCAL app.tenant_id and filters on current_setting('app.tenant_id', true)::uuid . The same query can work, and then fail with 22P02: invalid input syntax for type uuid: "" . The cause: once the transaction ends, the setting is an empty string, not NULL . I reproduced it on PostgreSQL 17.12, and every output below is real psql output. Setup CREATE TABLE invoices ( id integer PRIMARY KEY , tenant_id uuid ) ; INSERT INTO invoices VALUES ( 1 , '6f1c1c52-8a3e-4d0e-9a61-0b0f5a7d2c11' ) ; Reproduce: the same SELECT three times SELECT count (*)…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/currentsettinguuid-fails-only-after-set-local-the-setting-comes-back-as-an-empty-string-not-3oj9

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-12-15-postgresql-25p02-current-transaction-is-aborted-why-one-bad-row-wipes-out-the-rows-that-already-succeeded]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]

---
title: PostgreSQL 42702 column reference \"id\" is ambiguous — in a RETURNS TABLE
  function with no JOIN at all
date: '2026-12-17'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/postgresql-42702-column-reference-id-is-ambiguous-in-a-returns-table-function-with-no-join-at-2b79
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#zendesk'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]'
- '[[2026-12-15-postgresql-25p02-current-transaction-is-aborted-why-one-bad-row-wipes-out-the-rows-that-already-succeeded]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
status: unread
---

> **TL;DR:** One table, no JOIN, a plain SELECT id, name FROM users — and PostgreSQL says ERROR: 42702: column reference "id" is ambiguous . On top of that, CREATE FUNCTION succeeded; the error only shows up when you call the functio…

## What’s new and why it matters
One table, no JOIN, a plain SELECT id, name FROM users — and PostgreSQL says ERROR: 42702: column reference "id" is ambiguous . On top of that, CREATE FUNCTION succeeded; the error only shows up when you call the function. The culprit is RETURNS TABLE (id int, name text) . The output columns you declare in RETURNS TABLE are also PL/pgSQL variables inside the function body. So id could be the variable or the users.id column, and PostgreSQL refuses to guess. Reproduced on PostgreSQL 17.12 (Docker postgres:17 ). Every output below is real psql output ( psql -v VERBOSITY=verbose ). Setup CREATE TA…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/postgresql-42702-column-reference-id-is-ambiguous-in-a-returns-table-function-with-no-join-at-2b79

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-12-4-sql-null-traps-that-silently-break-your-queries-not-in-returns-0-rows]]
- [[2026-12-15-postgresql-25p02-current-transaction-is-aborted-why-one-bad-row-wipes-out-the-rows-that-already-succeeded]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]

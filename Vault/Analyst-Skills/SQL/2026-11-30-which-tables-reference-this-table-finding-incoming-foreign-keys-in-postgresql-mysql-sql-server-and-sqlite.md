---
title: Which Tables Reference This Table? Finding Incoming Foreign Keys in PostgreSQL,
  MySQL, SQL Server and SQLite
date: '2026-11-30'
source: https://dev.to/tbson87/which-tables-reference-this-table-finding-incoming-foreign-keys-in-postgresql-mysql-sql-server-2pgg
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]'
- '[[2026-08-14-schema-linting-vs-migration-linting-which-database-problems-each-one-can-see]]'
- '[[2026-10-28-mysql-workbench-alternative-er-diagrams-past-250-tables]]'
- '[[2026-11-27-natural-key-vs-surrogate-key-which-one-should-a-foreign-key-reference]]'
status: unread
---

> **TL;DR:** Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: Ask the catalogue for foreign keys whose referenced table is yours: pg_constraint.confrelid in PostgreSQ…

## What’s new and why it matters
Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: Ask the catalogue for foreign keys whose referenced table is yours: pg_constraint.confrelid in PostgreSQL, REFERENCED_TABLE_NAME in MySQL, sys.foreign_keys.referenced_object_id in SQL Server, and pragma_foreign_key_list across every table in SQLite. Then check two things the list does not tell you: whether a key appears once per partition, and whether it still enforces anything, because disabled and unvalidated keys are listed like the rest. To find the tables that reference a ta…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tbson87/which-tables-reference-this-table-finding-incoming-foreign-keys-in-postgresql-mysql-sql-server-2pgg

## Related notes
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]
- [[2026-08-14-schema-linting-vs-migration-linting-which-database-problems-each-one-can-see]]
- [[2026-10-28-mysql-workbench-alternative-er-diagrams-past-250-tables]]
- [[2026-11-27-natural-key-vs-surrogate-key-which-one-should-a-foreign-key-reference]]

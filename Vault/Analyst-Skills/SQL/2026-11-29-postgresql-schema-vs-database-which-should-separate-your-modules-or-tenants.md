---
title: 'PostgreSQL Schema vs Database: Which Should Separate Your Modules or Tenants?'
date: '2026-11-29'
source: https://dev.to/tbson87/postgresql-schema-vs-database-which-should-separate-your-modules-or-tenants-3p6h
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
- '[[2026-10-21-sql-server-int-to-bigint-primary-key-four-ways-to-change-it-and-what-each-one-costs]]'
- '[[2026-11-27-postgresql-drop-column-what-it-refuses-and-what-it-drops-without-a-warning]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]'
status: unread
---

> **TL;DR:** Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: Use schemas to separate modules that still reference each other: a foreign key, a join and a transaction…

## What’s new and why it matters
Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: Use schemas to separate modules that still reference each other: a foreign key, a join and a transaction all cross a schema and none crosses a database. Use a separate database only when two parts must never share a transaction, a connection or a backup. For tenants, a schema each works for tens or hundreds: 1,000 tenants of 10 empty tables took 427 MB and 50,415 catalog rows on PostgreSQL 18.3. In PostgreSQL, put two modules in separate schemas of one database when they still re…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tbson87/postgresql-schema-vs-database-which-should-separate-your-modules-or-tenants-3p6h

## Related notes
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-10-21-sql-server-int-to-bigint-primary-key-four-ways-to-change-it-and-what-each-one-costs]]
- [[2026-11-27-postgresql-drop-column-what-it-refuses-and-what-it-drops-without-a-warning]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]

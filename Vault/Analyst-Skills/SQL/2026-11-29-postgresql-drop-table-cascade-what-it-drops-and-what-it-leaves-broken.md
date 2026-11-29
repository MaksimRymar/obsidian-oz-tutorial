---
title: 'PostgreSQL DROP TABLE CASCADE: What It Drops, and What It Leaves Broken'
date: '2026-11-29'
source: https://dev.to/tbson87/postgresql-drop-table-cascade-what-it-drops-and-what-it-leaves-broken-91e
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-27-postgresql-drop-column-what-it-refuses-and-what-it-drops-without-a-warning]]'
- '[[2026-11-27-postgresql-unused-sequences-how-to-find-them-and-which-ones-are-safe-to-drop]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-10-01-changing-a-column-type-in-sqlite-the-table-rebuild-and-what-it-deletes]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]'
status: unread
---

> **TL;DR:** Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: DROP TABLE ... CASCADE does not delete the rows that reference the table. It drops the objects that depe…

## What’s new and why it matters
Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: DROP TABLE ... CASCADE does not delete the rows that reference the table. It drops the objects that depend on the table: foreign key constraints, views and views on those views, materialized views, policies, BEGIN ATOMIC functions, tables that inherit from it, columns typed with its row, and defaults that use its sequences. PostgreSQL lists them only in a NOTICE . Run the drop without CASCADE first, or inside a transaction, and read the list. DROP TABLE ... CASCADE in PostgreSQL…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/tbson87/postgresql-drop-table-cascade-what-it-drops-and-what-it-leaves-broken-91e

## Related notes
- [[2026-11-27-postgresql-drop-column-what-it-refuses-and-what-it-drops-without-a-warning]]
- [[2026-11-27-postgresql-unused-sequences-how-to-find-them-and-which-ones-are-safe-to-drop]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-10-01-changing-a-column-type-in-sqlite-the-table-rebuild-and-what-it-deletes]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]

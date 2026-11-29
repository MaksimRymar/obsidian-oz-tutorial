---
title: 'PostgreSQL Redundant Indexes: Is an Index on (a) Redundant When You Have (a,
  b)?'
date: '2026-11-29'
source: https://dev.to/tbson87/postgresql-redundant-indexes-is-an-index-on-a-redundant-when-you-have-a-b-1ang
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-27-postgresql-unused-sequences-how-to-find-them-and-which-ones-are-safe-to-drop]]'
- '[[2026-08-14-schema-linting-vs-migration-linting-which-database-problems-each-one-can-see]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-11-27-postgresql-drop-column-what-it-refuses-and-what-it-drops-without-a-warning]]'
status: unread
---

> **TL;DR:** Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: A plain b-tree index on (a) is redundant when another b-tree index starts with a , such as (a, b) : Post…

## What’s new and why it matters
Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: A plain b-tree index on (a) is redundant when another b-tree index starts with a , such as (a, b) : PostgreSQL 18.3 served the same lookup from the wider index with the same number of heap reads. Do not drop it on that rule if it is UNIQUE , uses a different operator class or has INCLUDE columns the wider one lacks, and judge a partial or hash index on its own. Usage counters will not tell you which one to drop. You can usually drop a PostgreSQL index on (a) once a b-tree index o…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tbson87/postgresql-redundant-indexes-is-an-index-on-a-redundant-when-you-have-a-b-1ang

## Related notes
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-27-postgresql-unused-sequences-how-to-find-them-and-which-ones-are-safe-to-drop]]
- [[2026-08-14-schema-linting-vs-migration-linting-which-database-problems-each-one-can-see]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-11-27-postgresql-drop-column-what-it-refuses-and-what-it-drops-without-a-warning]]

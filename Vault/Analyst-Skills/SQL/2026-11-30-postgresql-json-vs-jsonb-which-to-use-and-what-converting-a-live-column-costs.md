---
title: 'PostgreSQL json vs jsonb: Which to Use, and What Converting a Live Column
  Costs'
date: '2026-11-30'
source: https://dev.to/tbson87/postgresql-json-vs-jsonb-which-to-use-and-what-converting-a-live-column-costs-2ok0
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-18-mysql-utf8mb3-to-utf8mb4-what-convert-to-character-set-locks-refuses-and-silently-changes]]'
- '[[2026-11-24-sql-server-datetime-vs-datetime2-which-to-use-and-what-converting-an-existing-column-costs]]'
- '[[2026-11-27-postgresql-unused-sequences-how-to-find-them-and-which-ones-are-safe-to-drop]]'
status: unread
---

> **TL;DR:** Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: Use jsonb unless you need the exact text you were sent: json keeps whitespace, key order and duplicate k…

## What’s new and why it matters
Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: Use jsonb unless you need the exact text you were sent: json keeps whitespace, key order and duplicate keys, but the column itself cannot be indexed, compared, grouped or deduplicated, and every read parses it again. Converting a live json column to jsonb rewrites the table under a lock that blocks reads, fails outright on a \\u0000 escape or a lone surrogate, and silently keeps only the last of a duplicated key, so find those rows before the migration runs. Use jsonb for a JSON…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tbson87/postgresql-json-vs-jsonb-which-to-use-and-what-converting-a-live-column-costs-2ok0

## Related notes
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-18-mysql-utf8mb3-to-utf8mb4-what-convert-to-character-set-locks-refuses-and-silently-changes]]
- [[2026-11-24-sql-server-datetime-vs-datetime2-which-to-use-and-what-converting-an-existing-column-costs]]
- [[2026-11-27-postgresql-unused-sequences-how-to-find-them-and-which-ones-are-safe-to-drop]]

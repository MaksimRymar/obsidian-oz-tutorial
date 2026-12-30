---
title: 4 Silent Type & Relation Bugs When Migrating SQL DDL to Drizzle ORM and Prisma
  (Decimal Defaults, Multi-FKs & Composite PKs)
date: '2026-12-30'
source: https://dev.to/dev_in_the_fog/4-silent-type-relation-bugs-when-migrating-sql-ddl-to-drizzle-orm-and-prisma-decimal-defaults-1ipe
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]'
- '[[2026-12-18-running-sql-with-1-name-and-in-the-browser-three-bugs-hiding-behind-placeholders]]'
- '[[2026-10-15-how-to-format-sql-without-uploading-your-queries]]'
status: unread
---

> **TL;DR:** Migrating an existing PostgreSQL or MySQL CREATE TABLE dump into Drizzle ORM or Prisma looks like a straightforward regex mapping until you run tsc --noEmit or npx prisma validate on a real production schema. Here are fo…

## What’s new and why it matters
Migrating an existing PostgreSQL or MySQL CREATE TABLE dump into Drizzle ORM or Prisma looks like a straightforward regex mapping until you run tsc --noEmit or npx prisma validate on a real production schema. Here are four silent schema-codegen bugs that break builds or widen runtime nullability—and how to handle each one cleanly. 1. Drizzle numeric / decimal Columns Emit String Types, Not Numbers To prevent IEEE-754 floating-point rounding on currency and ledger fields, Drizzle ORM types numeric (Postgres) and decimal (MySQL) columns as TypeScript string by default. If your DDL contains amoun…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dev_in_the_fog/4-silent-type-relation-bugs-when-migrating-sql-ddl-to-drizzle-orm-and-prisma-decimal-defaults-1ipe

## Related notes
- [[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]
- [[2026-12-18-running-sql-with-1-name-and-in-the-browser-three-bugs-hiding-behind-placeholders]]
- [[2026-10-15-how-to-format-sql-without-uploading-your-queries]]

---
title: 4 PostgreSQL Migrations That Pass Tests in 2ms and Lock Production Solid
date: '2026-12-20'
source: https://dev.to/abaris_dev/4-postgresql-migrations-that-pass-tests-in-2ms-and-lock-production-solid-5103
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-18-the-backfill-is-the-migration-that-locks-updating-20-million-rows-in-batches]]'
- '[[2026-12-14-postgres-migration-locks-create-index-concurrently-not-valid-and-locktimeout]]'
- '[[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]'
- '[[2026-07-23-the-postgres-migration-that-locks-your-table-at-3am-and-how-to-catch-it-in-review]]'
status: unread
---

> **TL;DR:** A PostgreSQL migration runs in two milliseconds against a seeded CI database, passes every unit test, deploys cleanly, and then stalls every checkout request in production behind an ACCESS EXCLUSIVE lock. Here are the fo…

## What’s new and why it matters
A PostgreSQL migration runs in two milliseconds against a seeded CI database, passes every unit test, deploys cleanly, and then stalls every checkout request in production behind an ACCESS EXCLUSIVE lock. Here are the four migration patterns that cause most zero-downtime surprises on busy Postgres tables (PG 14 to 17): CREATE INDEX without CONCURRENTLY takes a SHARE lock that blocks all writes until the index build finishes. Wrapping CREATE INDEX CONCURRENTLY inside BEGIN ... COMMIT fails outright because Postgres forbids concurrent index builds inside a transaction block. ALTER TABLE ... ALTE…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/abaris_dev/4-postgresql-migrations-that-pass-tests-in-2ms-and-lock-production-solid-5103

## Related notes
- [[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-18-the-backfill-is-the-migration-that-locks-updating-20-million-rows-in-batches]]
- [[2026-12-14-postgres-migration-locks-create-index-concurrently-not-valid-and-locktimeout]]
- [[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]
- [[2026-07-23-the-postgres-migration-that-locks-your-table-at-3am-and-how-to-catch-it-in-review]]

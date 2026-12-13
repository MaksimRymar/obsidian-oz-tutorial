---
title: Postgres migrations that lock instead of failing
date: '2026-12-12'
source: https://dev.to/yamenebrahim/postgres-migrations-that-lock-instead-of-failing-3ffp
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]'
- '[[2026-08-14-schema-linting-vs-migration-linting-which-database-problems-each-one-can-see]]'
- '[[2026-07-23-the-postgres-migration-that-locks-your-table-at-3am-and-how-to-catch-it-in-review]]'
- '[[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]'
- '[[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
status: unread
---

> **TL;DR:** A migration that is wrong usually fails. A migration that takes the wrong lock does not fail. It succeeds, and while it runs, every write to that table waits. The statement that caused it looks completely ordinary in rev…

## What’s new and why it matters
A migration that is wrong usually fails. A migration that takes the wrong lock does not fail. It succeeds, and while it runs, every write to that table waits. The statement that caused it looks completely ordinary in review. That gap is why I built a checker: paste a migration, see which statements take a lock that blocks reads or writes, and what to write instead. Two facts that cover most incidents Postgres documents its table-level lock modes and which of them conflict. Two of them explain most production stories. Only ACCESS EXCLUSIVE blocks a plain SELECT . Every other mode lets reads thr…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yamenebrahim/postgres-migrations-that-lock-instead-of-failing-3ffp

## Related notes
- [[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]
- [[2026-08-14-schema-linting-vs-migration-linting-which-database-problems-each-one-can-see]]
- [[2026-07-23-the-postgres-migration-that-locks-your-table-at-3am-and-how-to-catch-it-in-review]]
- [[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]
- [[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]

---
title: 5 EF Core Migrations That Silently Lock Production Tables (and How to Catch
  Them in CI)
date: '2027-01-02'
source: https://dev.to/pratikcghag/5-ef-core-migrations-that-silently-lock-production-tables-and-how-to-catch-them-in-ci-21oe
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#library'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-20-4-postgresql-migrations-that-pass-tests-in-2ms-and-lock-production-solid]]'
- '[[2026-12-21-your-migration-added-an-index-and-locked-the-table-use-create-index-concurrently]]'
- '[[2026-08-14-schema-linting-vs-migration-linting-which-database-problems-each-one-can-see]]'
status: unread
---

> **TL;DR:** An Entity Framework Core migration that finishes in 12 milliseconds against a local Docker database with 50 rows can take down a 50-million-row production database for 20 minutes. Worse, most of these migrations look com…

## What’s new and why it matters
An Entity Framework Core migration that finishes in 12 milliseconds against a local Docker database with 50 rows can take down a 50-million-row production database for 20 minutes. Worse, most of these migrations look completely harmless during pull request review. There is no syntax error, no failed unit test, and no warning from dotnet ef migrations add . After scanning 3,008 migration files (2,379 EF Core migrations and 629 SQL scripts) across 18 open-source .NET repositories (including Bitwarden, Jellyfin, Elsa, ABP, eShop, Umbraco, Duende, Kavita, and BTCPay Server), here are the 5 migrati…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/pratikcghag/5-ef-core-migrations-that-silently-lock-production-tables-and-how-to-catch-them-in-ci-21oe

## Related notes
- [[2026-12-05-12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-20-4-postgresql-migrations-that-pass-tests-in-2ms-and-lock-production-solid]]
- [[2026-12-21-your-migration-added-an-index-and-locked-the-table-use-create-index-concurrently]]
- [[2026-08-14-schema-linting-vs-migration-linting-which-database-problems-each-one-can-see]]

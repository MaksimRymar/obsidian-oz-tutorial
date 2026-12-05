---
title: 12 PostgreSQL Migration Locks That Silently Take Down Production (and How to
  Catch Them in CI)
date: '2026-12-05'
source: https://dev.to/thnh_tphan_3fb70b2963/12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci-jgp
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tutorial'
related:
- '[[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]'
- '[[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
- '[[2026-07-23-the-postgres-migration-that-locks-your-table-at-3am-and-how-to-catch-it-in-review]]'
- '[[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]'
- '[[2026-08-14-alter-table-5-million-rows-and-the-deploy-that-took-down-the-site]]'
status: unread
---

> **TL;DR:** Every backend team running PostgreSQL in production eventually learns the hard way: a 1-line migration that runs in 5ms on staging can freeze production for 15 minutes when it acquires an ACCESS EXCLUSIVE lock behind a l…

## What’s new and why it matters
Every backend team running PostgreSQL in production eventually learns the hard way: a 1-line migration that runs in 5ms on staging can freeze production for 15 minutes when it acquires an ACCESS EXCLUSIVE lock behind a long-running query. The Top 5 Production Lock Traps CREATE INDEX without CONCURRENTLY : Acquires a SHARE lock, blocking all INSERT / UPDATE / DELETE traffic until the index finishes building. ADD CONSTRAINT ... FOREIGN KEY without NOT VALID : Locks both parent and child tables for a full sequential scan. Always split into ADD CONSTRAINT ... NOT VALID; followed by VALIDATE CONSTR…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/thnh_tphan_3fb70b2963/12-postgresql-migration-locks-that-silently-take-down-production-and-how-to-catch-them-in-ci-jgp

## Related notes
- [[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]
- [[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]
- [[2026-07-23-the-postgres-migration-that-locks-your-table-at-3am-and-how-to-catch-it-in-review]]
- [[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]
- [[2026-08-14-alter-table-5-million-rows-and-the-deploy-that-took-down-the-site]]

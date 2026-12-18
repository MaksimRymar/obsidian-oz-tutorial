---
title: 'VACUUM FULL, CLUSTER and REINDEX take the table offline: what to run instead'
date: '2026-12-18'
source: https://dev.to/yamenebrahim/vacuum-full-cluster-and-reindex-take-the-table-offline-what-to-run-instead-4jd2
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
- '[[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]'
- '[[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]'
- '[[2026-12-12-the-index-that-is-not-there-when-create-index-concurrently-fails]]'
- '[[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]'
- '[[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]'
status: unread
---

> **TL;DR:** You deleted 40% of a table and the disk usage did not move. VACUUM FULL will shrink it, and it will also take the table offline for as long as the rewrite takes. That trade-off is worth understanding before you run it on…

## What’s new and why it matters
You deleted 40% of a table and the disk usage did not move. VACUUM FULL will shrink it, and it will also take the table offline for as long as the rewrite takes. That trade-off is worth understanding before you run it on a production table. Here is what each of these commands actually does to a busy table, and what to run instead when you cannot afford the lock. The three commands, and the lock each takes Command Lock Rewrites the table Returns disk to the OS VACUUM SHARE UPDATE EXCLUSIVE no no VACUUM FULL ACCESS EXCLUSIVE yes yes CLUSTER ACCESS EXCLUSIVE yes, in index order yes REINDEX TABLE…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yamenebrahim/vacuum-full-cluster-and-reindex-take-the-table-offline-what-to-run-instead-4jd2

## Related notes
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]
- [[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]
- [[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]
- [[2026-12-12-the-index-that-is-not-there-when-create-index-concurrently-fails]]
- [[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]
- [[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]

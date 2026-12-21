---
title: When should I use a Postgres advisory lock?
date: '2026-12-21'
source: https://dev.to/omqkhafi/when-should-i-use-a-postgres-advisory-lock-4f8j
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-09-14-postgres-advisory-locks-are-not-the-lock-you-think]]'
- '[[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-12-16-azure-sql-elastic-pools-in-2026-20-databases-for-441-instead-of-1472-and-when-a-pool-costs-more]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
status: unread
---

> **TL;DR:** Short answer. Use one when the thing two processes must not do at the same time is not a row: "only one nightly report", "one importer per customer", "one migration of this shared resource". An advisory lock is a lock on…

## What’s new and why it matters
Short answer. Use one when the thing two processes must not do at the same time is not a row: "only one nightly report", "one importer per customer", "one migration of this shared resource". An advisory lock is a lock on a number you choose. Postgres releases it when the transaction ends ( pg_advisory_xact_lock ) or when the session ends ( pg_advisory_lock ), so a crash never leaves it stuck the way a locked = true flag does. The try forms return false instead of waiting, which is the "skip if it's already running" you usually want. The trap is the session form behind a connection pool: the lo…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/omqkhafi/when-should-i-use-a-postgres-advisory-lock-4f8j

## Related notes
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-09-14-postgres-advisory-locks-are-not-the-lock-you-think]]
- [[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-12-16-azure-sql-elastic-pools-in-2026-20-databases-for-441-instead-of-1472-and-when-a-pool-costs-more]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]

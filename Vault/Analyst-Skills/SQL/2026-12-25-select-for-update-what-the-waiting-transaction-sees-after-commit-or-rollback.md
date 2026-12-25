---
title: 'SELECT FOR UPDATE: what the waiting transaction sees after commit or rollback'
date: '2026-12-25'
source: https://dev.to/systemdesignsimple/select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback-262n
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-12-16-pay-out-exactly-once-a-conditional-update-as-a-lock-on-cloudflare-d1]]'
- '[[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]'
- '[[2026-09-22-advisory-locks-or-skip-locked-a-debate-for-agent-sql-workers]]'
- '[[2026-10-16-postgres-deadlock-detected-fix-the-lock-order-first-then-add-a-retry]]'
status: unread
---

> **TL;DR:** Two booking requests for seat 14A arrive in the same second. Each reads the seat as free, each writes a booking, and the seat is sold twice. Both reads were correct when they ran. The second request slipped through the g…

## What’s new and why it matters
Two booking requests for seat 14A arrive in the same second. Each reads the seat as free, each writes a booking, and the seat is sold twice. Both reads were correct when they ran. The second request slipped through the gap between its read and its write. What the lock does SELECT FOR UPDATE locks the row as though for update. Other transactions that try to update, delete or lock that row wait until the first transaction ends. A plain SELECT still reads it. There is no timer: a 10 minute checkout hold is your own held_until column, not the lock. The lock only protects against code that also ask…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/systemdesignsimple/select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback-262n

## Related notes
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-12-16-pay-out-exactly-once-a-conditional-update-as-a-lock-on-cloudflare-d1]]
- [[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]
- [[2026-09-22-advisory-locks-or-skip-locked-a-debate-for-agent-sql-workers]]
- [[2026-10-16-postgres-deadlock-detected-fix-the-lock-order-first-then-add-a-retry]]

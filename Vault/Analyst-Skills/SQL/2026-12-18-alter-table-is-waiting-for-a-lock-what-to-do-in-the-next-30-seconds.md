---
title: 'ALTER TABLE is waiting for a lock: what to do in the next 30 seconds'
date: '2026-12-18'
source: https://dev.to/yamenebrahim/alter-table-is-waiting-for-a-lock-what-to-do-in-the-next-30-seconds-3lf2
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#career'
- '#sql'
- '#tool'
related:
- '[[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]'
- '[[2026-09-29-one-long-select-one-alter-table-and-every-query-behind-them]]'
- '[[2026-10-15-the-4-kinds-of-alter-table-that-cause-production-incidents-and-a-5-minute-review-for-each]]'
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
- '[[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]'
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
status: unread
---

> **TL;DR:** Your migration has been sitting in pg_stat_activity for four minutes, state = active , wait_event_type = Lock . The deploy is stuck and the site is getting slower. Here is what is actually happening, and the order to fix…

## What’s new and why it matters
Your migration has been sitting in pg_stat_activity for four minutes, state = active , wait_event_type = Lock . The deploy is stuck and the site is getting slower. Here is what is actually happening, and the order to fix it in. A waiting ALTER is not the problem. The queue behind it is. ALTER TABLE needs ACCESS EXCLUSIVE , which conflicts with everything, including plain SELECT s. If another session holds a lock on that table, your ALTER waits. That on its own costs nothing. The damage is that Postgres queues lock requests in order. Every query that arrives after your waiting ALTER lines up be…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yamenebrahim/alter-table-is-waiting-for-a-lock-what-to-do-in-the-next-30-seconds-3lf2

## Related notes
- [[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]
- [[2026-09-29-one-long-select-one-alter-table-and-every-query-behind-them]]
- [[2026-10-15-the-4-kinds-of-alter-table-that-cause-production-incidents-and-a-5-minute-review-for-each]]
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]
- [[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]

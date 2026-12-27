---
title: How do I see which session is blocking my query in Postgres?
date: '2026-12-27'
source: https://dev.to/omqkhafi/how-do-i-see-which-session-is-blocking-my-query-in-postgres-3hd3
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-22-why-does-alter-table-hang-and-block-every-query-in-postgres]]'
- '[[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]'
- '[[2026-12-09-postgres-idle-in-transaction-sessions-piling-up-fix]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-12-26-which-lock-does-your-alter-table-take-measured-on-postgresql-15-to-19]]'
status: unread
---

> **TL;DR:** Short answer. Ask pg_stat_activity for sessions waiting on a Lock , and pg_blocking_pids(pid) for who they wait on. Follow the chain to the session that blocks others and waits for no one: that's the root. Most often it…

## What’s new and why it matters
Short answer. Ask pg_stat_activity for sessions waiting on a Lock , and pg_blocking_pids(pid) for who they wait on. Follow the chain to the session that blocks others and waits for no one: that's the root. Most often it is idle in transaction , an app that changed a row and then went off to do something else without committing. pg_cancel_backend() doesn't help there (there is nothing running to cancel); pg_terminate_backend() ends the session, rolls back its transaction, and frees the queue. Tested on PostgreSQL 17.12, okmodel 0.12.2, and Bun 1.4.4. pid | app | state | waiting_on | blocked_by…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/omqkhafi/how-do-i-see-which-session-is-blocking-my-query-in-postgres-3hd3

## Related notes
- [[2026-12-22-why-does-alter-table-hang-and-block-every-query-in-postgres]]
- [[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]
- [[2026-12-09-postgres-idle-in-transaction-sessions-piling-up-fix]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-12-26-which-lock-does-your-alter-table-take-measured-on-postgresql-15-to-19]]

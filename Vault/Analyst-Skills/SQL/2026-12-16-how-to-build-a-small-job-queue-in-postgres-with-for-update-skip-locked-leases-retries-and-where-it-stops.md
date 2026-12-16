---
title: How to build a small job queue in Postgres with FOR UPDATE SKIP LOCKED (leases,
  retries and where it stops)
date: '2026-12-16'
source: https://dev.to/delayrun/how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-5c3e
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
- '[[2026-11-09-tracking-smm-order-status-in-bulk-a-cron-job-that-emails-you-only-when-something-breaks]]'
status: unread
---

> **TL;DR:** Reliable HTTP cron and delayed-job scheduling with automatic retries and full run logs — delay.run A background job queue sounds like it needs a broker, a new service to run and a new thing to monitor. For a lot of appli…

## What’s new and why it matters
Reliable HTTP cron and delayed-job scheduling with automatic retries and full run logs — delay.run A background job queue sounds like it needs a broker, a new service to run and a new thing to monitor. For a lot of applications (a few jobs per second, one database already in production) a table in Postgres is the simpler choice. It commits together with your data, it needs no extra infrastructure, and you can look at it with SELECT . The old objection was that two workers would grab the same row or block each other. Since PostgreSQL 9.5, FOR UPDATE SKIP LOCKED removed it: a worker asks for the…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/delayrun/how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-5c3e

## Related notes
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]
- [[2026-11-09-tracking-smm-order-status-in-bulk-a-cron-job-that-emails-you-only-when-something-breaks]]

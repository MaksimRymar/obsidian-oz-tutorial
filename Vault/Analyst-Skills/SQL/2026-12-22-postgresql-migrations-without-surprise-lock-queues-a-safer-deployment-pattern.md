---
title: 'PostgreSQL migrations without surprise lock queues: a safer deployment pattern'
date: '2026-12-22'
source: https://dev.to/woojinlim530/postgresql-migrations-without-surprise-lock-queues-a-safer-deployment-pattern-4a6b
domain: SQL
relevance: 🔴
tags:
- '#best-practice'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]'
- '[[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]'
- '[[2026-12-15-alter-column-type-when-it-rewrites-the-table-and-the-cases-that-skip-it]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-12-21-your-migration-added-an-index-and-locked-the-table-use-create-index-concurrently]]'
- '[[2026-07-06-create-index-is-a-write-outage-in-disguise]]'
status: unread
---

> **TL;DR:** A schema change that finishes quickly in a test database can wait behind a transaction in production. When the requested lock conflicts with other sessions, the lock queue can become a bottleneck even before the DDL star…

## What’s new and why it matters
A schema change that finishes quickly in a test database can wait behind a transaction in production. When the requested lock conflicts with other sessions, the lock queue can become a bottleneck even before the DDL starts. The objective is not to promise zero downtime. It is to bound lock acquisition, minimize avoidable write-blocking operations, and have a recovery path. 1. Create indexes while writes continue A regular CREATE INDEX allows reads but blocks ordinary writes against the indexed table. The concurrent variant avoids that particular write-blocking lock: SET lock_timeout = '2s' ; S…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/woojinlim530/postgresql-migrations-without-surprise-lock-queues-a-safer-deployment-pattern-4a6b

## Related notes
- [[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]
- [[2026-12-19-how-do-i-add-a-foreign-key-to-a-big-postgres-table-without-blocking-writes]]
- [[2026-12-15-alter-column-type-when-it-rewrites-the-table-and-the-cases-that-skip-it]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-12-21-your-migration-added-an-index-and-locked-the-table-use-create-index-concurrently]]
- [[2026-07-06-create-index-is-a-write-outage-in-disguise]]

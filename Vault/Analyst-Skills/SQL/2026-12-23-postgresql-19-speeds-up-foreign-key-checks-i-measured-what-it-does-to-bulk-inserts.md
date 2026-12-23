---
title: PostgreSQL 19 Speeds Up Foreign Key Checks. I Measured What It Does to Bulk
  Inserts
date: '2026-12-23'
source: https://medium.com/@patelsonam097/postgresql-19-speeds-up-foreign-key-checks-i-measured-what-it-does-to-bulk-inserts-3f84d0c44c83?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-10-23-using-claude-to-plan-a-fast-and-safe-bulk-load-with-postgres-copy]]'
- '[[2026-12-19-stop-dropping-foreign-keys-for-speed-postgres-just-made-those-inserts-2x-faster]]'
- '[[2026-06-02-postgresql-for-data-engineers-indexes-bulk-loads-and-the-patterns-that-actually-matter]]'
- '[[2026-04-13-foreign-key-cascades-in-sql]]'
- '[[2026-12-13-postgresql-constraints-not-null-unique-foreign-key-and-check]]'
- '[[2026-11-18-why-count-on-postgresql-took-14-seconds-and-the-2-line-fix-that-runs-in-1ms]]'
status: unread
---

> **TL;DR:** Loading 1 million rows took 0.9 seconds. Then I added 3 foreign keys, and the same load took 24.2 seconds. Continue reading on Medium »

## What’s new and why it matters
Loading 1 million rows took 0.9 seconds. Then I added 3 foreign keys, and the same load took 24.2 seconds. Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@patelsonam097/postgresql-19-speeds-up-foreign-key-checks-i-measured-what-it-does-to-bulk-inserts-3f84d0c44c83?source=rss------sql-5

## Related notes
- [[2026-10-23-using-claude-to-plan-a-fast-and-safe-bulk-load-with-postgres-copy]]
- [[2026-12-19-stop-dropping-foreign-keys-for-speed-postgres-just-made-those-inserts-2x-faster]]
- [[2026-06-02-postgresql-for-data-engineers-indexes-bulk-loads-and-the-patterns-that-actually-matter]]
- [[2026-04-13-foreign-key-cascades-in-sql]]
- [[2026-12-13-postgresql-constraints-not-null-unique-foreign-key-and-check]]
- [[2026-11-18-why-count-on-postgresql-took-14-seconds-and-the-2-line-fix-that-runs-in-1ms]]

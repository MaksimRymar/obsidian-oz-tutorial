---
title: What VACUUM Actually Does in Postgres, and Why It Falls Behind
date: '2026-11-28'
source: https://dev.to/mia_keller_ffd2584c046ecb/what-vacuum-actually-does-in-postgres-and-why-it-falls-behind-23ab
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-09-08-postgres-autovacuum-isnt-keeping-up-diagnosing-bloat-long-transactions-and-wraparound-warnings]]'
- '[[2026-11-15-why-is-count-so-slow-on-large-tables]]'
- '[[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
status: unread
---

> **TL;DR:** Your indexes look fine, the query has not changed, but the table keeps getting slower. One cause people miss is VACUUM falling behind. Postgres does not free space the moment a row is updated or deleted. Until VACUUM run…

## What’s new and why it matters
Your indexes look fine, the query has not changed, but the table keeps getting slower. One cause people miss is VACUUM falling behind. Postgres does not free space the moment a row is updated or deleted. Until VACUUM runs, the old versions of those rows are still there, taking up pages that every query has to work through. Here is what VACUUM actually does, why it falls behind, and how to check it before it becomes a problem. Why dead rows exist at all Postgres uses MVCC, which means readers do not block writers. When you update a row, Postgres writes a new version of it and leaves the old ver…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mia_keller_ffd2584c046ecb/what-vacuum-actually-does-in-postgres-and-why-it-falls-behind-23ab

## Related notes
- [[2026-09-08-postgres-autovacuum-isnt-keeping-up-diagnosing-bloat-long-transactions-and-wraparound-warnings]]
- [[2026-11-15-why-is-count-so-slow-on-large-tables]]
- [[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]

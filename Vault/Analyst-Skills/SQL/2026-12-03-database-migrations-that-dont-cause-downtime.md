---
title: Database Migrations That Don't Cause Downtime
date: '2026-12-03'
source: https://dev.to/evolred/database-migrations-that-dont-cause-downtime-2h06
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#library'
- '#sql'
- '#tool'
related:
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-10-15-the-4-kinds-of-alter-table-that-cause-production-incidents-and-a-5-minute-review-for-each]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]'
- '[[2026-08-29-why-your-sql-server-database-is-slow-and-how-to-fix-it]]'
- '[[2026-02-24-stop-using-any-the-wrong-way-in-rails]]'
status: unread
---

> **TL;DR:** The worst production incidents we've seen usually came from database migrations that seemed routine, not from bugs. This risk applies whether you're running a single well-organised monolith or a distributed system; in th…

## What’s new and why it matters
The worst production incidents we've seen usually came from database migrations that seemed routine, not from bugs. This risk applies whether you're running a single well-organised monolith or a distributed system; in the latter, it tends to compound. A column rename that looked innocuous, a NOT NULL constraint added to a table that turned out to have more rows than anyone had checked, an index that locked a table for twenty minutes during peak traffic. These are almost always avoidable, and the technique isn't exotic. It's a specific way of thinking about schema changes that most teams never…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/evolred/database-migrations-that-dont-cause-downtime-2h06

## Related notes
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-10-15-the-4-kinds-of-alter-table-that-cause-production-incidents-and-a-5-minute-review-for-each]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]
- [[2026-08-29-why-your-sql-server-database-is-slow-and-how-to-fix-it]]
- [[2026-02-24-stop-using-any-the-wrong-way-in-rails]]

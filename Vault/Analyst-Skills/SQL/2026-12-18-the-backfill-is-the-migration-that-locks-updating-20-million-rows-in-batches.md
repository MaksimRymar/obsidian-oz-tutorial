---
title: 'The backfill is the migration that locks: updating 20 million rows in batches'
date: '2026-12-18'
source: https://dev.to/yamenebrahim/the-backfill-is-the-migration-that-locks-updating-20-million-rows-in-batches-3b8j
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
- '[[2026-12-15-alter-column-type-when-it-rewrites-the-table-and-the-cases-that-skip-it]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-09-08-postgres-autovacuum-isnt-keeping-up-diagnosing-bloat-long-transactions-and-wraparound-warnings]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
- '[[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]'
status: unread
---

> **TL;DR:** Most Postgres migration advice is about DDL: which ALTER takes which lock, and how to avoid the rewrite. Then the DDL finishes in milliseconds and the deploy still takes the site down, because the part that touches every…

## What’s new and why it matters
Most Postgres migration advice is about DDL: which ALTER takes which lock, and how to avoid the rewrite. Then the DDL finishes in milliseconds and the deploy still takes the site down, because the part that touches every row is an UPDATE . The shape I see most often: someone adds a column, then fills it in one statement. UPDATE orders SET region_id = 42 WHERE region_id IS NULL ; On a table with 20 million rows that is not a lock problem in the ALTER TABLE sense. It takes ROW EXCLUSIVE , which does not block reads. It still hurts, for four reasons. It runs for minutes inside one transaction. Ev…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yamenebrahim/the-backfill-is-the-migration-that-locks-updating-20-million-rows-in-batches-3b8j

## Related notes
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]
- [[2026-12-15-alter-column-type-when-it-rewrites-the-table-and-the-cases-that-skip-it]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-09-08-postgres-autovacuum-isnt-keeping-up-diagnosing-bloat-long-transactions-and-wraparound-warnings]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]
- [[2026-08-15-why-your-postgres-migration-locked-the-whole-table-and-the-pattern-that-doesnt]]

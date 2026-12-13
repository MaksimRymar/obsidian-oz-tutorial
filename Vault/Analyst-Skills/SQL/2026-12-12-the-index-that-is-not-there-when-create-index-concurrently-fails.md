---
title: 'The index that is not there: when CREATE INDEX CONCURRENTLY fails'
date: '2026-12-12'
source: https://dev.to/yamenebrahim/the-index-that-is-not-there-when-create-index-concurrently-fails-50b0
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]'
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** CREATE INDEX CONCURRENTLY is the right advice for building an index without blocking writes. It also has a failure mode that costs people an afternoon: when it fails, it leaves an index behind that looks real in the cata…

## What’s new and why it matters
CREATE INDEX CONCURRENTLY is the right advice for building an index without blocking writes. It also has a failure mode that costs people an afternoon: when it fails, it leaves an index behind that looks real in the catalog, is ignored by every query, and still slows down every write. Why it can fail A concurrent build is not one operation. Postgres writes the index definition into the catalog as invalid, scans the table twice in separate transactions, and only at the end marks the index valid. Between those steps it waits for transactions that could still touch the table. Anything that interr…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yamenebrahim/the-index-that-is-not-there-when-create-index-concurrently-fails-50b0

## Related notes
- [[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

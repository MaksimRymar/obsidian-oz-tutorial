---
title: Seven "just in case" indexes made my bulk insert 6x slower and write 5.7x the
  WAL
date: '2026-12-24'
source: https://dev.to/muhammad_adnan_61b78b9816/seven-just-in-case-indexes-made-my-bulk-insert-6x-slower-and-write-57x-the-wal-1fga
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]'
- '[[2026-11-12-stop-using-offset-for-pagination-keyset-pagination-is-10000x-faster-on-deep-pages]]'
- '[[2026-11-19-the-same-query-went-from-007-ms-to-151-ms-on-its-6th-run-because-postgres-switched-to-a-generic-plan]]'
- '[[2026-10-10-sql-indexes-explained-for-people-who-just-got-yelled-at-by-a-slow-dashboard]]'
- '[[2026-10-19-indexes-in-postgresql]]'
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
status: unread
---

> **TL;DR:** Indexes are the first fix for a slow read, so tables collect them: one for the admin filter, one for a report, one someone added "in case we search by email". Every index makes reads cheaper and writes more expensive, be…

## What’s new and why it matters
Indexes are the first fix for a slow read, so tables collect them: one for the admin filter, one for a report, one someone added "in case we search by email". Every index makes reads cheaper and writes more expensive, because every INSERT has to add an entry to every index on the table. I measured how much more expensive, on the same table with 0, 3 and 7 extra indexes. The setup PostgreSQL 16, shared_buffers = 256 MB, a local server. An orders table with 2,000,000 existing rows and a bigint identity primary key. The extra indexes are the ordinary kind a real orders table picks up: 3 extra: cu…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/muhammad_adnan_61b78b9816/seven-just-in-case-indexes-made-my-bulk-insert-6x-slower-and-write-57x-the-wal-1fga

## Related notes
- [[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]
- [[2026-11-12-stop-using-offset-for-pagination-keyset-pagination-is-10000x-faster-on-deep-pages]]
- [[2026-11-19-the-same-query-went-from-007-ms-to-151-ms-on-its-6th-run-because-postgres-switched-to-a-generic-plan]]
- [[2026-10-10-sql-indexes-explained-for-people-who-just-got-yelled-at-by-a-slow-dashboard]]
- [[2026-10-19-indexes-in-postgresql]]
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]

---
title: SLOB-style random reads on an existing HammerDB dataset
date: '2026-12-17'
source: https://dev.to/franckpachot/slob-style-random-reads-on-an-existing-hammerdb-dataset-3feo
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-08-04-optimizing-an-18-tb-azure-sql-hyperscale-database-part-3-the-real-cost-of-indexes]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
status: unread
---

> **TL;DR:** A page missing from PostgreSQL's shared buffers can still be served by the local server, like from filesystem buffers remaining in available memory. In Azure HorizonDB , they can be served by a local SSD cache, and that…

## What’s new and why it matters
A page missing from PostgreSQL's shared buffers can still be served by the local server, like from filesystem buffers remaining in available memory. In Azure HorizonDB , they can be served by a local SSD cache, and that is exposed in EXPLAIN with SSDCACHE option. I used it to compare three passes over the same heap-page addresses: 100% SSD-cache misses, 100% SSD-cache hits after shared-buffer eviction, and finally 100% shared-buffer hits. This is useful when you already have a large database: you don't need to load another synthetic dataset just to test the read path (as I did in a previous po…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/franckpachot/slob-style-random-reads-on-an-existing-hammerdb-dataset-3feo

## Related notes
- [[2026-08-04-optimizing-an-18-tb-azure-sql-hyperscale-database-part-3-the-real-cost-of-indexes]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]

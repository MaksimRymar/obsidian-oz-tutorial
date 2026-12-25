---
title: 'The Index Layer Weighs 30 GB: 3,510 Indexes, 38 Duplicate Twins and 53 MB
  the Planner Cannot Use'
date: '2026-12-25'
source: https://dev.to/soccerdream_ai/the-index-layer-weighs-30-gb-3510-indexes-38-duplicate-twins-and-53-mb-the-planner-cannot-use-5ac5
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
related:
- '[[2026-12-12-the-index-that-is-not-there-when-create-index-concurrently-fails]]'
- '[[2026-11-29-postgresql-redundant-indexes-is-an-index-on-a-redundant-when-you-have-a-b]]'
- '[[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-12-15-xmin-says-who-wrote-the-row-updatedat-says-when-on-88-of-this-ledger-they-disagree]]'
status: unread
---

> **TL;DR:** A table stores rows. An index stores a second copy of selected columns, ordered for lookup, then pays maintenance on every write for the rest of its life. information_schema lists columns; the cost lives in pg_index , pg…

## What’s new and why it matters
A table stores rows. An index stores a second copy of selected columns, ordered for lookup, then pays maintenance on every write for the rest of its life. information_schema lists columns; the cost lives in pg_index , pg_class and the usage counters. On 2026-12-25, the production PostgreSQL 15.18 schema behind SoccerDream AI held 2,012 ordinary tables in public and 3,510 indexes. Valid indexes occupy 32,621,993,984 bytes, 30.38 GiB, against 116.54 GiB for the database and 34.20 GiB for table heaps: the index layer is 26.1 percent of the database and 88.8 percent of the heap. Catalog counts com…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/soccerdream_ai/the-index-layer-weighs-30-gb-3510-indexes-38-duplicate-twins-and-53-mb-the-planner-cannot-use-5ac5

## Related notes
- [[2026-12-12-the-index-that-is-not-there-when-create-index-concurrently-fails]]
- [[2026-11-29-postgresql-redundant-indexes-is-an-index-on-a-redundant-when-you-have-a-b]]
- [[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-12-15-xmin-says-who-wrote-the-row-updatedat-says-when-on-88-of-this-ledger-they-disagree]]

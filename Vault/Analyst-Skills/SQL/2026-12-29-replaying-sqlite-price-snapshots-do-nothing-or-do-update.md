---
title: 'Replaying SQLite Price Snapshots: DO NOTHING or DO UPDATE?'
date: '2026-12-29'
source: https://dev.to/norahassan26/replaying-sqlite-price-snapshots-do-nothing-or-do-update-ph4
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-12-29-sqlite-aggregates-api-call-times-and-retry-counts-by-endpoint]]'
- '[[2026-12-20-why-maxtimestamp-can-return-two-latest-order-states]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** Decide which price survives a replay Use ON CONFLICT(batch, item) DO NOTHING when the first price accepted for a batch must survive subsequent writes. Use DO UPDATE SET price=excluded.price when a later write is allowed…

## What’s new and why it matters
Decide which price survives a replay Use ON CONFLICT(batch, item) DO NOTHING when the first price accepted for a batch must survive subsequent writes. Use DO UPDATE SET price=excluded.price when a later write is allowed to correct that price. Both policies keep two rows in this offline Python probe. The morning price differs by 100. A test that checks only the row count would pass under either policy. Define what counts as the same snapshot The table has a composite primary key of (batch, item) . The synthetic input contains three writes in a deliberate order. Record US:42 in batch am at 1099…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/norahassan26/replaying-sqlite-price-snapshots-do-nothing-or-do-update-ph4

## Related notes
- [[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-12-29-sqlite-aggregates-api-call-times-and-retry-counts-by-endpoint]]
- [[2026-12-20-why-maxtimestamp-can-return-two-latest-order-states]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

---
title: Why ROW_NUMBER() can hide a conflict before a Delta MERGE
date: '2026-12-15'
source: https://dev.to/mario_paricio_d7d4fca94e8/why-rownumber-can-hide-a-conflict-before-a-delta-merge-4ff2
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-15-xmin-says-who-wrote-the-row-updatedat-says-when-on-88-of-this-ledger-they-disagree]]'
- '[[2026-10-17-joins-in-sql]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-11-20-ducklake-vs-iceberg-which-table-format-for-a-small-team]]'
status: unread
---

> **TL;DR:** Shuffle four rows and a seemingly sensible deduplication rule can pick a different stock level. The batch below holds updates for SKU K700 . Two arrive at 14:20 with stock 31 and 36, the 31 row appears twice, and an olde…

## What’s new and why it matters
Shuffle four rows and a seemingly sensible deduplication rule can pick a different stock level. The batch below holds updates for SKU K700 . Two arrive at 14:20 with stock 31 and 36, the 31 row appears twice, and an older row from 13:05 says 50. The target table already holds 40. The usual pre-merge cleanup is ROW_NUMBER() OVER (PARTITION BY sku ORDER BY updated_at DESC) filtered to rn = 1 . It always returns exactly one row per key. A Delta MERGE can fail when several source rows try to update the same target row. This filter can make the error disappear. It also hides the conflict. When two…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mario_paricio_d7d4fca94e8/why-rownumber-can-hide-a-conflict-before-a-delta-merge-4ff2

## Related notes
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-15-xmin-says-who-wrote-the-row-updatedat-says-when-on-88-of-this-ledger-they-disagree]]
- [[2026-10-17-joins-in-sql]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-11-20-ducklake-vs-iceberg-which-table-format-for-a-small-team]]

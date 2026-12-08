---
title: Filter Before or After LIMIT? A Worked Pagination Test for the Hoist Refactor
date: '2026-12-08'
source: https://dev.to/hackrs_6393/filter-before-or-after-limit-a-worked-pagination-test-for-the-hoist-refactor-i1g
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#sql'
- '#tableau'
- '#tool'
related:
- '[[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
status: unread
---

> **TL;DR:** Filter Before or After LIMIT? A Worked Pagination Test for the Hoist Refactor The PostgreSQL LIMIT documentation recommends ordering LIMIT results uniquely to make page boundaries predictable, and it suggests combining a…

## What’s new and why it matters
Filter Before or After LIMIT? A Worked Pagination Test for the Hoist Refactor The PostgreSQL LIMIT documentation recommends ordering LIMIT results uniquely to make page boundaries predictable, and it suggests combining a tied sort column with a unique key ( https://www.postgresql.org/docs/18/queries-limit.html ). That fact is about ordering, not about where a filter runs. A hoist refactor that moves a status filter from inside the query to application code after LIMIT can leave the ordering deterministic while changing which rows appear on each page index. This article gives a hand-checkable t…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/hackrs_6393/filter-before-or-after-limit-a-worked-pagination-test-for-the-hoist-refactor-i1g

## Related notes
- [[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]

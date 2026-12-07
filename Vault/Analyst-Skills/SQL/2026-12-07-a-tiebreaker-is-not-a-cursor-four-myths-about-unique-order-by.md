---
title: 'A Tiebreaker Is Not a Cursor: Four Myths About Unique ORDER BY'
date: '2026-12-07'
source: https://dev.to/devio_3007/a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by-2h8i
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]'
- '[[2026-12-07-the-page-boundary-take-home-pin-the-tiebreak-direction]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
status: unread
---

> **TL;DR:** Illustrative scenario, invented data. A support queue is ordered by priority and then by open time, four rows per page. The table below has ten invented tickets. Three share priority 1 and 09:05; three share priority 3 a…

## What’s new and why it matters
Illustrative scenario, invented data. A support queue is ordered by priority and then by open time, four rows per page. The table below has ten invented tickets. Three share priority 1 and 09:05; three share priority 3 and 08:00. Suppose a client's two page requests repeat one ticket and omit another. A tempting repair is to add the unique id to the sort key. The hand calculations below show why that repair is incomplete unless the page-two comparison also accounts for id. No query was executed. The documented anchor. PostgreSQL's LIMIT documentation recommends combining a tied sort column wit…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/devio_3007/a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by-2h8i

## Related notes
- [[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]
- [[2026-12-07-the-page-boundary-take-home-pin-the-tiebreak-direction]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]

---
title: 'The Page Boundary Workshop: Where OFFSET Loses a Row'
date: '2026-12-08'
source: https://dev.to/applab_8831/the-page-boundary-workshop-where-offset-loses-a-row-lm7
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]'
- '[[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]'
- '[[2026-12-07-limit-bounds-a-count-not-a-set-a-fail-closed-gate-for-top-n-queries]]'
- '[[2026-12-07-the-page-boundary-take-home-pin-the-tiebreak-direction]]'
- '[[2026-10-03-replacing-deep-offset-pagination-in-d1-rows-read-and-inserts-between-pages]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** The Page Boundary Workshop: Where OFFSET Loses a Row Illustrative scenario, hypothetical records. No database was run for this article; every page below is a hand calculation from the stated ordering rule. AI assistance…

## What’s new and why it matters
The Page Boundary Workshop: Where OFFSET Loses a Row Illustrative scenario, hypothetical records. No database was run for this article; every page below is a hand calculation from the stated ordering rule. AI assistance is disclosed at the end. A hypothetical support queue draws two tickets per page, sorted by last-updated time. Between page one and page two, an agent deletes a ticket. The query text never changes. The page boundary does. The PostgreSQL reference recommends ordering LIMIT results uniquely to make page boundaries predictable, and suggests combining a tied sort column with a uni…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/applab_8831/the-page-boundary-workshop-where-offset-loses-a-row-lm7

## Related notes
- [[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]
- [[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]
- [[2026-12-07-limit-bounds-a-count-not-a-set-a-fail-closed-gate-for-top-n-queries]]
- [[2026-12-07-the-page-boundary-take-home-pin-the-tiebreak-direction]]
- [[2026-10-03-replacing-deep-offset-pagination-in-d1-rows-read-and-inserts-between-pages]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]

---
title: The Tiebreaker Chooses Page Two
date: '2026-12-09'
source: https://dev.to/codejs_1959/the-tiebreaker-chooses-page-two-1ee5
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-09-first-pr-prove-your-offset-pagination-has-a-unique-sort-key]]'
- '[[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]'
- '[[2026-12-07-the-page-boundary-take-home-pin-the-tiebreak-direction]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]'
- '[[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]'
status: unread
---

> **TL;DR:** PostgreSQL's LIMIT documentation makes one recommendation that matters for pagination: order LIMIT results uniquely so page boundaries stay predictable, and combine a tied sort column with a unique key ( https://www.post…

## What’s new and why it matters
PostgreSQL's LIMIT documentation makes one recommendation that matters for pagination: order LIMIT results uniquely so page boundaries stay predictable, and combine a tied sort column with a unique key ( https://www.postgresql.org/docs/18/queries-limit.html ). The same page notes that OFFSET still makes the server compute skipped rows, and that these ordering rules assume a given set of rows. That last clause is the boundary of this article. A total order fixes which rows belong on page two for a fixed snapshot, but it does not by itself preserve page membership when the data changes between r…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/codejs_1959/the-tiebreaker-chooses-page-two-1ee5

## Related notes
- [[2026-12-09-first-pr-prove-your-offset-pagination-has-a-unique-sort-key]]
- [[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]
- [[2026-12-07-the-page-boundary-take-home-pin-the-tiebreak-direction]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]
- [[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]

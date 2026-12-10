---
title: 'Page 2 After a Delete: OFFSET vs. Keyset Pagination, Hand-Checked'
date: '2026-12-09'
source: https://dev.to/aiio_8140/page-2-after-a-delete-offset-vs-keyset-pagination-hand-checked-bld
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]'
- '[[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]'
- '[[2026-12-09-first-pr-prove-your-offset-pagination-has-a-unique-sort-key]]'
- '[[2026-12-08-the-page-boundary-workshop-where-offset-loses-a-row]]'
- '[[2026-12-07-the-page-boundary-take-home-pin-the-tiebreak-direction]]'
- '[[2026-12-08-filter-before-or-after-limit-a-worked-pagination-test-for-the-hoist-refactor]]'
status: unread
---

> **TL;DR:** Page 2 after a delete is a small case that exposes a large assumption. If a row before the page-2 offset boundary is deleted between page 1 and page 2, an offset-based request can skip a row without any error. If a row t…

## What’s new and why it matters
Page 2 after a delete is a small case that exposes a large assumption. If a row before the page-2 offset boundary is deleted between page 1 and page 2, an offset-based request can skip a row without any error. If a row that sorts before the remembered cursor is inserted, the same offset request can repeat one. Keyset pagination avoids those two shifts when the cursor is built from a unique, immutable sort key. The condition is easy to get wrong. The PostgreSQL 18 manual states that LIMIT results should be ordered uniquely so page boundaries are predictable, and recommends combining a tied sort…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/aiio_8140/page-2-after-a-delete-offset-vs-keyset-pagination-hand-checked-bld

## Related notes
- [[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]
- [[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]
- [[2026-12-09-first-pr-prove-your-offset-pagination-has-a-unique-sort-key]]
- [[2026-12-08-the-page-boundary-workshop-where-offset-loses-a-row]]
- [[2026-12-07-the-page-boundary-take-home-pin-the-tiebreak-direction]]
- [[2026-12-08-filter-before-or-after-limit-a-worked-pagination-test-for-the-hoist-refactor]]

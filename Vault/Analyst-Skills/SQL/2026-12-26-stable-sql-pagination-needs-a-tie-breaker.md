---
title: Stable SQL Pagination Needs a Tie-Breaker
date: '2026-12-26'
source: https://dev.to/roktim_ashraful/stable-sql-pagination-needs-a-tie-breaker-5ann
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-11-16-oracle-fusion-rest-api-returns-only-25-invoices-page-through-with-limit-offset-and-hasmore]]'
- '[[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]'
- '[[2026-07-09-stop-using-offset-for-pagination-switching-to-cursor-based-filtering-for-massive-datasets]]'
- '[[2026-12-09-the-tiebreaker-chooses-page-two]]'
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
- '[[2026-12-20-why-maxtimestamp-can-return-two-latest-order-states]]'
status: unread
---

> **TL;DR:** A sorted list feels like the easiest output there is, until two rows tie. If a table can have several records with the same timestamp, sorting by that timestamp alone does not specify their relative order. WITH events (…

## What’s new and why it matters
A sorted list feels like the easiest output there is, until two rows tie. If a table can have several records with the same timestamp, sorting by that timestamp alone does not specify their relative order. WITH events ( id , happened_at ) AS ( VALUES ( 1 , timestamp '2026-06-01 09:00' ) , ( 2 , timestamp '2026-06-01 09:00' ) , ( 3 , timestamp '2026-06-01 08:00' ) ) SELECT id FROM events ORDER BY happened_at DESC , id DESC LIMIT 2 OFFSET 0 ; Page 1 returns IDs 2, 1 , in that order. The unique id breaks the tie. That makes paging deterministic for unchanged data; it does not stop inserts or dele…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/roktim_ashraful/stable-sql-pagination-needs-a-tie-breaker-5ann

## Related notes
- [[2026-11-16-oracle-fusion-rest-api-returns-only-25-invoices-page-through-with-limit-offset-and-hasmore]]
- [[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]
- [[2026-07-09-stop-using-offset-for-pagination-switching-to-cursor-based-filtering-for-massive-datasets]]
- [[2026-12-09-the-tiebreaker-chooses-page-two]]
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]
- [[2026-12-20-why-maxtimestamp-can-return-two-latest-order-states]]

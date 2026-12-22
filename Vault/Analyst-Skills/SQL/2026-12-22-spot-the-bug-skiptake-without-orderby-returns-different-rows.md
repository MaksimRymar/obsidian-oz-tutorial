---
title: 'Spot the Bug: Skip/Take without OrderBy returns different rows'
date: '2026-12-22'
source: https://dev.to/theconklingroup/spot-the-bug-skiptake-without-orderby-returns-different-rows-2jk2
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-07-sql-server-pagination-offset-fetch-vs-keyset-paging]]'
- '[[2026-11-18-entity-framework-core-performance-8-common-mistakes-and-how-to-fix-them]]'
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
- '[[2026-09-28-group-by-aggregate-functions-explained-the-where-vs-having-mistake-almost-everyone-makes]]'
- '[[2026-03-08-understanding-group-by-in-sql]]'
- '[[2026-05-29-part-11-indexes-and-performance]]'
status: unread
---

> **TL;DR:** var page = await _db . Orders . Skip ( ( pageNumber - 1 ) * pageSize ) . Take ( pageSize ) . ToListAsync ( ) ; The bug. Without an ORDER BY , SQL doesn't promise any row order, and it can change between requests. Rows re…

## What’s new and why it matters
var page = await _db . Orders . Skip ( ( pageNumber - 1 ) * pageSize ) . Take ( pageSize ) . ToListAsync ( ) ; The bug. Without an ORDER BY , SQL doesn't promise any row order, and it can change between requests. Rows repeat on one page and vanish from another. EF Core warns about it for Skip / Take , which is easy to miss. The fix. Sort, and add a unique tiebreaker so equal values stay stable: var page = await _db . Orders . OrderByDescending ( o => o . CreatedAt ) . ThenBy ( o => o . Id ) . Skip ( ( pageNumber - 1 ) * pageSize ) . Take ( pageSize ) . ToListAsync ( ) ; For large tables, consi…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/theconklingroup/spot-the-bug-skiptake-without-orderby-returns-different-rows-2jk2

## Related notes
- [[2026-12-07-sql-server-pagination-offset-fetch-vs-keyset-paging]]
- [[2026-11-18-entity-framework-core-performance-8-common-mistakes-and-how-to-fix-them]]
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]
- [[2026-09-28-group-by-aggregate-functions-explained-the-where-vs-having-mistake-almost-everyone-makes]]
- [[2026-03-08-understanding-group-by-in-sql]]
- [[2026-05-29-part-11-indexes-and-performance]]

---
title: Nearest-Store Search for a Magento 2 Store Finder
date: '2026-12-22'
source: https://dev.to/aylelite_fdb8fce6a0f4ce96/nearest-store-search-for-a-magento-2-store-finder-3jn4
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-15-sql-and-dax-three-habits-for-fast-readable-queries]]'
- '[[2026-10-04-the-fetch-first-story-from-rownumber-in-12c-back-to-rownum-in-23ai-and-a-limit-equivalent-for-postgresql]]'
- '[[2026-10-19-joins-window-functions-ctes-and-subqueries]]'
- '[[2026-03-25-the-only-sql-cheatsheet-youll-ever-need-with-real-examples]]'
- '[[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]'
- '[[2026-03-08-sql-queries-asked-in-interview]]'
status: unread
---

> **TL;DR:** The Haversine formula gives the distance between two coordinates: sql SELECT name, 6371 * ACOS(LEAST(1, COS(RADIANS(:lat)) * COS(RADIANS(latitude)) * COS(RADIANS(longitude) - RADIANS(:lng)) + SIN(RADIANS(:lat2)) * SIN(RA…

## What’s new and why it matters
The Haversine formula gives the distance between two coordinates: sql SELECT name, 6371 * ACOS(LEAST(1, COS(RADIANS(:lat)) * COS(RADIANS(latitude)) * COS(RADIANS(longitude) - RADIANS(:lng)) + SIN(RADIANS(:lat2)) * SIN(RADIANS(latitude)) )) AS distance_km FROM vendor_store_location WHERE is_active = 1 HAVING distance_km <= :radius ORDER BY distance_km LIMIT 20; Bind the values instead of concatenating them. For large datasets, filter by a latitude and longitude bounding box first so fewer rows need the calculation.

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/aylelite_fdb8fce6a0f4ce96/nearest-store-search-for-a-magento-2-store-finder-3jn4

## Related notes
- [[2026-11-15-sql-and-dax-three-habits-for-fast-readable-queries]]
- [[2026-10-04-the-fetch-first-story-from-rownumber-in-12c-back-to-rownum-in-23ai-and-a-limit-equivalent-for-postgresql]]
- [[2026-10-19-joins-window-functions-ctes-and-subqueries]]
- [[2026-03-25-the-only-sql-cheatsheet-youll-ever-need-with-real-examples]]
- [[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]
- [[2026-03-08-sql-queries-asked-in-interview]]

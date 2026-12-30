---
title: 'PostGIS Nearest Neighbour: 10 Seconds vs 0.3 ms, and Why the Fast Query Was
  Still Wrong'
date: '2026-12-30'
source: https://dev.to/geoapihub/postgis-nearest-neighbour-10-seconds-vs-03-ms-and-why-the-fast-query-was-still-wrong-2e90
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-24-postgis-spatial-joins-883-extra-trees-1590-missing-ones-and-no-error]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
status: unread
---

> **TL;DR:** One building in Tamil Nadu, India, is 889 m from the nearest hospital. My query said 10.8 km . There was no error, and the SQL was correct. This post covers how to make a nearest-neighbour query fast, then why a fast and…

## What’s new and why it matters
One building in Tamil Nadu, India, is 889 m from the nearest hospital. My query said 10.8 km . There was no error, and the SQL was correct. This post covers how to make a nearest-neighbour query fast, then why a fast and correct query can still give the wrong answer. It's the written version of Episode 9 of my PostGIS course. The data comes from Overture Maps : 25,211,132 buildings in Tamil Nadu, and 10,377 hospitals in and around the state. The obvious query Find the five buildings closest to one point: SELECT gid FROM tn_buildings ORDER BY ST_Distance ( geom , ST_SetSRID ( ST_MakePoint ( 78.…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/geoapihub/postgis-nearest-neighbour-10-seconds-vs-03-ms-and-why-the-fast-query-was-still-wrong-2e90

## Related notes
- [[2026-12-24-postgis-spatial-joins-883-extra-trees-1590-missing-ones-and-no-error]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-12-24-a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]

---
title: 'Moving ArcGIS Enterprise Data to PostGIS: The Count Matched, 2 Trees Were
  Lost'
date: '2026-12-11'
source: https://dev.to/geoapihub/moving-arcgis-enterprise-data-to-postgis-the-count-matched-2-trees-were-lost-11ch
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
- '[[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** When I worked with government departments, I kept meeting the same situation: the data lives in ArcGIS Enterprise on the department's own servers , and the team wants to try open source without switching anything off. Th…

## What’s new and why it matters
When I worked with government departments, I kept meeting the same situation: the data lives in ArcGIS Enterprise on the department's own servers , and the team wants to try open source without switching anything off. The first step is always the same: get a copy of the data into PostGIS. And the first try is always the same: one ogr2ogr command. I tried it on real government data. The row count matched exactly, and the copy was still wrong. The data The District of Columbia runs a public ArcGIS Enterprise 11.5 server. Its street tree layer ( DDOT/UFATrees2/FeatureServer/0 ) is a good stand-in…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/geoapihub/moving-arcgis-enterprise-data-to-postgis-the-count-matched-2-trees-were-lost-11ch

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
- [[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]

---
title: 'PostGIS Spatial Joins: 883 Extra Trees, 1,590 Missing Ones, and No Error'
date: '2026-12-24'
source: https://dev.to/geoapihub/postgis-spatial-joins-883-extra-trees-1590-missing-ones-and-no-error-17i3
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-29-teaching-yourself-sql-when-your-job-is-ops]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-06-13-top-12-sql-interview-problems-for-data-engineers-with-answers]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
status: unread
---

> **TL;DR:** I counted 224,474 trees per grid cell, then added up the cells. The total was 225,357 . That's 883 trees too many, and PostgreSQL reported no error. This is the written version of Episode 8 of my PostGIS course. It also…

## What’s new and why it matters
I counted 224,474 trees per grid cell, then added up the cells. The total was 225,357 . That's 883 trees too many, and PostgreSQL reported no error. This is the written version of Episode 8 of my PostGIS course. It also answers a question giocondo asked under the previous post : if two wards share a border and a point sits exactly on it, which ward gets the point? The data is real: 8 wards and 224,474 street trees from Washington DC's open data. The basic spatial join A normal join matches an ID with an ID. A spatial join matches a place with a place: SELECT w . ward_id , count (*) FROM trees…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/geoapihub/postgis-spatial-joins-883-extra-trees-1590-missing-ones-and-no-error-17i3

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-29-teaching-yourself-sql-when-your-job-is-ops]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-06-13-top-12-sql-interview-problems-for-data-engineers-with-answers]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]

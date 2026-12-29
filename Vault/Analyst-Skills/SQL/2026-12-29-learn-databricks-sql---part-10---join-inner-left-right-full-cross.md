---
title: 'Learn Databricks SQL - Part 10 - JOIN: inner, left, right, full, cross'
date: '2026-12-29'
source: https://dev.to/stefanko-ch/learn-databricks-sql-part-10-join-inner-left-right-full-cross-22af
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** Where does each bike belong? The table bikes has only a number for that, home_station_id . The name of the station is in another table, stations . A join brings the two together: Eleven bikes have a line to a station. Tw…

## What’s new and why it matters
Where does each bike belong? The table bikes has only a number for that, home_station_id . The name of the station is in another table, stations . A join brings the two together: Eleven bikes have a line to a station. Two rows don't have one: bike 11, which has no home station, and Littau, a station without a bike. The kinds of join differ in what they do with these two. Every query on the bike rental ran on a Databricks SQL warehouse, and every result table is what came back. The short version . . . FROM a JOIN b ON a . id = b . id -- only the rows that match . . . FROM a LEFT JOIN b ON a . i…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/stefanko-ch/learn-databricks-sql-part-10-join-inner-left-right-full-cross-22af

## Related notes
- [[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

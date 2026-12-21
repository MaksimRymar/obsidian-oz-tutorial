---
title: How to count first visits by lead source in SQLite without double-counting
  buyers
date: '2026-12-21'
source: https://dev.to/qdnco/how-to-count-first-visits-by-lead-source-in-sqlite-without-double-counting-buyers-4nn1
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-12-11-why-a-left-join-can-drop-rows-you-expected-to-keep]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-03-09-sql-window-functions-dont-have-to-be-scary]]'
- '[[2026-09-09-sql-joins]]'
- '[[2026-12-02-rank-vs-denserank-vs-rownumber-how-sql-ranks-ties-with-runnable-examples]]'
status: unread
---

> **TL;DR:** One buyer enquires through search on Monday, fills out a property portal form on Tuesday, then visits the same project twice. Join the two enquiries to the two visits by buyer ID and you get four rows. For a first-visit…

## What’s new and why it matters
One buyer enquires through search on Monday, fills out a property portal form on Tuesday, then visits the same project twice. Join the two enquiries to the two visits by buyer ID and you get four rows. For a first-visit report, only one should count. Here’s a runnable SQLite example with synthetic data for a single project. We credit the earliest enquiry and count a buyer once if they complete a visit on that day or within the next seven days. Day numbers are integers. A visit means a completed visit, excluding bookings and cancellations. WITH events ( buyer , day , source , stage ) AS ( VALUE…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/qdnco/how-to-count-first-visits-by-lead-source-in-sqlite-without-double-counting-buyers-4nn1

## Related notes
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-12-11-why-a-left-join-can-drop-rows-you-expected-to-keep]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-03-09-sql-window-functions-dont-have-to-be-scary]]
- [[2026-09-09-sql-joins]]
- [[2026-12-02-rank-vs-denserank-vs-rownumber-how-sql-ranks-ties-with-runnable-examples]]

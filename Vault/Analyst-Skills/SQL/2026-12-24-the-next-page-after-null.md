---
title: The Next Page After Null
date: '2026-12-24'
source: https://dev.to/mstdokumaci/the-next-page-after-null-540b
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-12-17-offset-pagination-lies-when-the-rows-move]]'
- '[[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]'
- '[[2026-09-23-one-real-scan-counts-a-hundred-ranking-a-curation-queue-by-your-own-users]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
status: unread
---

> **TL;DR:** How cursor pagination loses rows when a sort column is allowed to be empty Most lists in an app show you a few rows and a button for more. The button makes a promise: if the list holds still and you keep pressing, you wi…

## What’s new and why it matters
How cursor pagination loses rows when a sort column is allowed to be empty Most lists in an app show you a few rows and a button for more. The button makes a promise: if the list holds still and you keep pressing, you will see every row, once. An ordinary query can break that promise without saying a word. Here is a list to break it with: five tasks, shown two at a time. Task priority created_at Pay the rent 10 1 Call the plumber 5 2 Water the plants 1 3 Sort the photos NULL 4 Fix the chair NULL 5 The higher number comes first, and the last two tasks have no priority at all, which is normal. N…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mstdokumaci/the-next-page-after-null-540b

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-12-17-offset-pagination-lies-when-the-rows-move]]
- [[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]
- [[2026-09-23-one-real-scan-counts-a-hundred-ranking-a-curation-queue-by-your-own-users]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]

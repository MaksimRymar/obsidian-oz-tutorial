---
title: How to Find and Fix Blocking in SQL Server
date: '2026-12-09'
source: https://dev.to/biglandnetwork/how-to-find-and-fix-blocking-in-sql-server-6ai
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-31-how-to-fix-sql-server-deadlocks-causes-detection-and-real-fixes]]'
- '[[2026-11-20-sql-server-columnstore-indexes-fast-reporting-on-large-tables]]'
- '[[2026-11-19-how-to-delete-or-update-millions-of-rows-in-sql-server-safely-batching]]'
- '[[2026-11-09-database-indexing-101-how-to-stop-slow-sql-queries-before-they-kill-your-app]]'
- '[[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]'
- '[[2026-11-28-stop-counting-n1-queries-by-eye-one-rule-finds-them-all]]'
status: unread
---

> **TL;DR:** This tutorial was originally published on biglandnetwork.com . It is part of the free SQL Server for Beginners series, with a 10-minute video for every lesson. One slow query is annoying. A pile of sessions all waiting o…

## What’s new and why it matters
This tutorial was originally published on biglandnetwork.com . It is part of the free SQL Server for Beginners series, with a 10-minute video for every lesson. One slow query is annoying. A pile of sessions all waiting on one forgotten transaction can stop an entire application. This guide shows how to see who is blocking whom in SQL Server, find the session at the root of the chain and fix the problem without making things worse. What blocking actually is Blocking happens when one session holds a lock that another session needs. The second session simply waits. This is normal for a few millis…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/biglandnetwork/how-to-find-and-fix-blocking-in-sql-server-6ai

## Related notes
- [[2026-10-31-how-to-fix-sql-server-deadlocks-causes-detection-and-real-fixes]]
- [[2026-11-20-sql-server-columnstore-indexes-fast-reporting-on-large-tables]]
- [[2026-11-19-how-to-delete-or-update-millions-of-rows-in-sql-server-safely-batching]]
- [[2026-11-09-database-indexing-101-how-to-stop-slow-sql-queries-before-they-kill-your-app]]
- [[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]
- [[2026-11-28-stop-counting-n1-queries-by-eye-one-rule-finds-them-all]]

---
title: NOLOCK Is Giving You Wrong Numbers. Switch SQL Server to RCSI Instead (2026)
date: '2026-12-20'
source: https://dev.to/lingamsuyambu/nolock-is-giving-you-wrong-numbers-switch-sql-server-to-rcsi-instead-2026-4gjo
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]'
- '[[2026-10-31-how-to-fix-sql-server-deadlocks-causes-detection-and-real-fixes]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
status: unread
---

> **TL;DR:** If your codebase is full of WITH (NOLOCK) , you're not alone. It usually starts the same way: a report blocks an order screen, someone adds NOLOCK, the blocking stops, and the hint spreads to every query "just to be safe…

## What’s new and why it matters
If your codebase is full of WITH (NOLOCK) , you're not alone. It usually starts the same way: a report blocks an order screen, someone adds NOLOCK, the blocking stops, and the hint spreads to every query "just to be safe." The problem is that NOLOCK doesn't make reads safe. It makes them dirty . And SQL Server already has a setting that stops readers and writers blocking each other without giving you wrong answers: Read Committed Snapshot Isolation (RCSI) . Here's the short walkthrough on video, then the details below. What NOLOCK actually does NOLOCK is the same as READ UNCOMMITTED . The quer…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/lingamsuyambu/nolock-is-giving-you-wrong-numbers-switch-sql-server-to-rcsi-instead-2026-4gjo

## Related notes
- [[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]
- [[2026-10-31-how-to-fix-sql-server-deadlocks-causes-detection-and-real-fixes]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]

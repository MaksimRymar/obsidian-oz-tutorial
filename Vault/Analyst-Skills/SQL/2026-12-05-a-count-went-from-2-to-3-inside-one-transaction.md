---
title: A Count Went From 2 to 3 Inside One Transaction
date: '2026-12-05'
source: https://medium.com/@mizcausevic/a-count-went-from-2-to-3-inside-one-transaction-3a2bb3fc66f9?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-09-08-a-faster-alternative-to-duckdb]]'
- '[[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]'
- '[[2026-12-05-two-sessions-added-10-each-and-only-one-stuck]]'
- '[[2026-03-01-the-postgresql---operator-that-quietly-killed-our-indexes]]'
- '[[2026-10-01-building-a-database-monitoring-dashboard-with-claudes-help]]'
- '[[2026-10-04-product-analyst-vs-data-engineer-what-changed-when-i-switched]]'
status: unread
---

> **TL;DR:** The same filtered count returned 2 then 3 at READ COMMITTED. At REPEATABLE READ it returned 2 both times while the insert committed next… Continue reading on Medium »

## What’s new and why it matters
The same filtered count returned 2 then 3 at READ COMMITTED. At REPEATABLE READ it returned 2 both times while the insert committed next… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@mizcausevic/a-count-went-from-2-to-3-inside-one-transaction-3a2bb3fc66f9?source=rss------sql-5

## Related notes
- [[2026-09-08-a-faster-alternative-to-duckdb]]
- [[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]
- [[2026-12-05-two-sessions-added-10-each-and-only-one-stuck]]
- [[2026-03-01-the-postgresql---operator-that-quietly-killed-our-indexes]]
- [[2026-10-01-building-a-database-monitoring-dashboard-with-claudes-help]]
- [[2026-10-04-product-analyst-vs-data-engineer-what-changed-when-i-switched]]

---
title: Your Dashboard Runs the Same Query All Day
date: '2026-12-25'
source: https://dev.to/tl77/your-dashboard-runs-the-same-query-all-day-3m4n
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#feature'
- '#sql'
- '#tableau'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
- '[[2026-12-05-ai-cant-be-trusted-with-the-numbers-yet-an-open-source-morning-brief-for-business-owners-where-a-model-never-writes-one]]'
- '[[2026-09-05-what-actually-happens-in-a-database-index-and-why-half-of-them-do-nothing]]'
- '[[2026-12-16-azure-sql-elastic-pools-in-2026-20-databases-for-441-instead-of-1472-and-when-a-pool-costs-more]]'
status: unread
---

> **TL;DR:** Originally published on Medium: https://medium.com/@tl77/your-dashboard-runs-the-same-query-all-day-150b1f2c6482 Materialized views, summary tables or an app cache for admin dashboards and stats screens in Postgres: when…

## What’s new and why it matters
Originally published on Medium: https://medium.com/@tl77/your-dashboard-runs-the-same-query-all-day-150b1f2c6482 Materialized views, summary tables or an app cache for admin dashboards and stats screens in Postgres: when each one fits and how stale is fine. Picture a Monday at 9:02. Someone in sales opens the admin dashboard, and the "Revenue by region" card starts spinning. Behind it, Postgres joins orders, order items, products and customers, groups a few million rows by week, and hands back the same twelve numbers it gave the support lead at 8:57. At 9:10 the CEO opens the same page on a ph…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tl77/your-dashboard-runs-the-same-query-all-day-3m4n

## Related notes
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]
- [[2026-12-05-ai-cant-be-trusted-with-the-numbers-yet-an-open-source-morning-brief-for-business-owners-where-a-model-never-writes-one]]
- [[2026-09-05-what-actually-happens-in-a-database-index-and-why-half-of-them-do-nothing]]
- [[2026-12-16-azure-sql-elastic-pools-in-2026-20-databases-for-441-instead-of-1472-and-when-a-pool-costs-more]]

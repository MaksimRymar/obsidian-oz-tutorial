---
title: 'One analytics warehouse, two SQL dialects, and a growth loop: the analyst''s
  side of a self-hosted UBA'
date: '2026-12-08'
source: https://dev.to/tx7do/one-analytics-warehouse-two-sql-dialects-and-a-growth-loop-the-analysts-side-of-a-self-hosted-k6m
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-09-as-of-is-not-the-same-as-current]]'
- '[[2026-04-04-i-tried-to-analyze-sql-lineage-across-15-databases-everything-broke-until-i-did-this]]'
- '[[2026-07-27-my-llm-app-was-charging-rent-controlled-tenants-penthouse-prices-so-i-built-a-router-to-fix-it]]'
status: unread
---

> **TL;DR:** Deep dive into GoWind UBA 's analyst-facing design ( SDKs covered collection; this covers what analysts actually touch — a dual-engine SQL cookbook with injection-safe dimensions, and a growth loop that goes from "see th…

## What’s new and why it matters
Deep dive into GoWind UBA 's analyst-facing design ( SDKs covered collection; this covers what analysts actually touch — a dual-engine SQL cookbook with injection-safe dimensions, and a growth loop that goes from "see the funnel leak" to "run the AB experiment"). The warehouse: fact tables on two engines Analytics data lives in gw_uba on Apache Doris (default) or ClickHouse — same business model, different SQL dialects. Core tables: events_fact , sessions_fact , risk_events , path_features , plus dimensions ( users_dim , objects_dim ), id_mapping (cross-device identity), and user_tags . The di…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tx7do/one-analytics-warehouse-two-sql-dialects-and-a-growth-loop-the-analysts-side-of-a-self-hosted-k6m

## Related notes
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-09-as-of-is-not-the-same-as-current]]
- [[2026-04-04-i-tried-to-analyze-sql-lineage-across-15-databases-everything-broke-until-i-did-this]]
- [[2026-07-27-my-llm-app-was-charging-rent-controlled-tenants-penthouse-prices-so-i-built-a-router-to-fix-it]]

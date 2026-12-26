---
title: Your dbt incremental model is quietly dropping late data. Add a lookback window.
date: '2026-12-26'
source: https://dev.to/bzucker4/your-dbt-incremental-model-is-quietly-dropping-late-data-add-a-lookback-window-256e
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-09-03-dbt-incremental-models-duplicate-rows-when-uniquekey-is-null-and-the-fix-is-off-by-default]]'
- '[[2026-12-26-turn-customer-messages-into-columns-with-three-sql-functions-on-databricks]]'
- '[[2026-12-21-sql-window-functions-for-beginners-rank-running-total-and-growth]]'
- '[[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
status: unread
---

> **TL;DR:** The incremental model most of us write first looks like this: { { config ( materialized = 'incremental' , unique_key = 'event_id' ) } } select event_id , user_id , event_type , event_at , _loaded_at from { { ref ( 'stg_e…

## What’s new and why it matters
The incremental model most of us write first looks like this: { { config ( materialized = 'incremental' , unique_key = 'event_id' ) } } select event_id , user_id , event_type , event_at , _loaded_at from { { ref ( 'stg_events' ) } } { % if is_incremental ( ) % } where event_at > ( select max ( event_at ) from { { this } } ) { % endif % } It's fast, and it looks right. But it has a gap. Mobile apps send events hours after they happen. Loaders retry. A batch from yesterday lands this morning. Any row whose event_at is older than the newest row already in the table is skipped forever, and nothing…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bzucker4/your-dbt-incremental-model-is-quietly-dropping-late-data-add-a-lookback-window-256e

## Related notes
- [[2026-09-03-dbt-incremental-models-duplicate-rows-when-uniquekey-is-null-and-the-fix-is-off-by-default]]
- [[2026-12-26-turn-customer-messages-into-columns-with-three-sql-functions-on-databricks]]
- [[2026-12-21-sql-window-functions-for-beginners-rank-running-total-and-growth]]
- [[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]

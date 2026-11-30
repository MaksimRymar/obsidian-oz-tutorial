---
title: A JOIN can double your report without creating an order
date: '2026-11-30'
source: https://dev.to/journeysofar/a-join-can-double-your-report-without-creating-an-order-a62
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-10-03-replacing-deep-offset-pagination-in-d1-rows-read-and-inserts-between-pages]]'
- '[[2026-10-30-canadas-open-baby-food-data-a-1000x-unit-label-a-10x-table-slip-and-lead-vs-the-fdas-action-levels]]'
- '[[2026-10-24-alpaca-partial-fills-count-7-shares-not-10]]'
- '[[2026-11-20-sql-server-columnstore-indexes-fast-reporting-on-large-tables]]'
- '[[2026-09-15-sql-joins-explained]]'
status: unread
---

> **TL;DR:** The dream of a trading bot is rather pleasant: write some Python, let the rules run, and reclaim an afternoon. Before evaluating any strategy, though, check whether the report is counting the same thing twice. We ran a s…

## What’s new and why it matters
The dream of a trading bot is rather pleasant: write some Python, let the rules run, and reclaim an afternoon. Before evaluating any strategy, though, check whether the report is counting the same thing twice. We ran a small, independently written Python/SQLite demonstration using 420 synthetic price observations . These were invented numbers, not downloaded prices. A simplified 50/200-observation moving-average rule switched between long and flat, recording a toy order at the next synthetic step when the target changed. This was not a market backtest or a reproduction of a forum trading syste…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/journeysofar/a-join-can-double-your-report-without-creating-an-order-a62

## Related notes
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-10-03-replacing-deep-offset-pagination-in-d1-rows-read-and-inserts-between-pages]]
- [[2026-10-30-canadas-open-baby-food-data-a-1000x-unit-label-a-10x-table-slip-and-lead-vs-the-fdas-action-levels]]
- [[2026-10-24-alpaca-partial-fills-count-7-shares-not-10]]
- [[2026-11-20-sql-server-columnstore-indexes-fast-reporting-on-large-tables]]
- [[2026-09-15-sql-joins-explained]]

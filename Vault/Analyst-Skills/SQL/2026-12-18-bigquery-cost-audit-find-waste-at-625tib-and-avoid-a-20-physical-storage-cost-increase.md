---
title: 'BigQuery cost audit: Find waste at $6.25/TiB and avoid a 20% physical storage
  cost increase'
date: '2026-12-18'
source: https://dev.to/joshua_lee_57b8a0eb3486b2/bigquery-cost-audit-find-waste-at-625tib-and-avoid-a-20-physical-storage-cost-increase-2c98
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-11-29-model-an-ai-receptionists-monthly-bill-in-40-lines-of-python-per-minute-vs-per-caller-vs-per-call-pricing]]'
status: unread
---

> **TL;DR:** On an on-demand BigQuery project, 10 TiB billed at $6.25/TiB comes to $62.50 before discounts or allowances. That's a reason to investigate repeat scans, not a reason to call all 10 TiB waste. Storage needs the same disc…

## What’s new and why it matters
On an on-demand BigQuery project, 10 TiB billed at $6.25/TiB comes to $62.50 before discounts or allowances. That's a reason to investigate repeat scans, not a reason to call all 10 TiB waste. Storage needs the same discipline: a dataset can compress well and still cost more on physical billing once you include time travel and fail-safe. BQLeak is a browser tool for working through both questions from BigQuery metadata. Here are four edge cases we checked while reviewing the audit, with small, reproducible examples rather than claims about a production bill. 1. Drop script parents, not early f…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/joshua_lee_57b8a0eb3486b2/bigquery-cost-audit-find-waste-at-625tib-and-avoid-a-20-physical-storage-cost-increase-2c98

## Related notes
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-11-29-model-an-ai-receptionists-monthly-bill-in-40-lines-of-python-per-minute-vs-per-caller-vs-per-call-pricing]]

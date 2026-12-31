---
title: 'Two BigQuery MERGE Mistakes That Broke Our Nightly Jobs: Duplicate Keys and
  Partial Delta Batches'
date: '2026-12-31'
source: https://dev.to/ccman82/two-bigquery-merge-mistakes-that-broke-our-nightly-jobs-duplicate-keys-and-partial-delta-batches-18b3
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-12-15-why-rownumber-can-hide-a-conflict-before-a-delta-merge]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-12-31-day-230-joins-and-how-a-join-can-inflate-your-numbers]]'
- '[[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]'
- '[[2026-10-13-snowflake-sql-patterns-for-revenue-reporting]]'
- '[[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]'
status: unread
---

> **TL;DR:** MERGE in BigQuery is the standard workhorse for applying CDC upserts from a staging table into a clean warehouse table. Most pipelines run fine for months until two classic edge cases show up in upstream data. Mistake 1:…

## What’s new and why it matters
MERGE in BigQuery is the standard workhorse for applying CDC upserts from a staging table into a clean warehouse table. Most pipelines run fine for months until two classic edge cases show up in upstream data. Mistake 1: Un-deduplicated source rows crash the entire MERGE with HTTP 400 If your staging batch contains two events for the same primary key (for example, an order updated twice within the same 15-minute window), matching both rows against an existing target row causes BigQuery to abort the entire statement: UPDATE/MERGE must match at most one source row for each target row Never join…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ccman82/two-bigquery-merge-mistakes-that-broke-our-nightly-jobs-duplicate-keys-and-partial-delta-batches-18b3

## Related notes
- [[2026-12-15-why-rownumber-can-hide-a-conflict-before-a-delta-merge]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-12-31-day-230-joins-and-how-a-join-can-inflate-your-numbers]]
- [[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]
- [[2026-10-13-snowflake-sql-patterns-for-revenue-reporting]]
- [[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]

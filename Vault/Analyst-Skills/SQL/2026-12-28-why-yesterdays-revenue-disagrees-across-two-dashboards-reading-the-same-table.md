---
title: Why 'yesterday's revenue' disagrees across two dashboards reading the same
  table
date: '2026-12-28'
source: https://dev.to/datahashi/why-yesterdays-revenue-disagrees-across-two-dashboards-reading-the-same-table-4pe2
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
- '[[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]'
- '[[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]'
- '[[2026-12-13-the-silent-sql-bug-that-inflates-revenue-in-almost-every-warehouse]]'
status: unread
---

> **TL;DR:** Every global product team eventually gets this Slack message on Monday morning: "Why does the Finance sheet say Sunday revenue was $1,200 , while the Ops dashboard says $450 ? Both are querying orders ." You check the fi…

## What’s new and why it matters
Every global product team eventually gets this Slack message on Monday morning: "Why does the Finance sheet say Sunday revenue was $1,200 , while the Ops dashboard says $450 ? Both are querying orders ." You check the filters. Both filter status = 'paid' . Both sum the exact same amount_usd column. There are no join fan-outs and no duplicate rows. Yet the two daily numbers are completely different — because one query grouped by UTC calendar date and the other grouped by local business date . The 4-row reproduction Suppose your backend correctly stores all timestamps in UTC ( TIMESTAMPTZ ), whi…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/datahashi/why-yesterdays-revenue-disagrees-across-two-dashboards-reading-the-same-table-4pe2

## Related notes
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]
- [[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]
- [[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]
- [[2026-12-13-the-silent-sql-bug-that-inflates-revenue-in-almost-every-warehouse]]

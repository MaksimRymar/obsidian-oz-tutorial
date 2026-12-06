---
title: Find every custom parameter your GA4 implementation actually sends (a key-inventory
  query)
date: '2026-12-06'
source: https://dev.to/logicalweb/find-every-custom-parameter-your-ga4-implementation-actually-sends-a-key-inventory-query-2pjp
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
related:
- '[[2026-11-23-ga4-bigquery-unnest-how-to-extract-eventparams-without-the-nulls-and-errors]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
- '[[2026-09-07-subqueries-ctes-in-sql-what-they-are-and-when-to-use-each]]'
- '[[2026-02-24-stop-using-any-the-wrong-way-in-rails]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
status: unread
---

> **TL;DR:** Every GA4 implementation drifts from its documentation. Someone added a parameter for a campaign in March; a developer renamed one in June; the measurement plan says plan_type but the site sends planType . Before you wri…

## What’s new and why it matters
Every GA4 implementation drifts from its documentation. Someone added a parameter for a campaign in March; a developer renamed one in June; the measurement plan says plan_type but the site sends planType . Before you write analysis SQL against custom dimensions, you need the inventory of what actually arrives — and BigQuery will just tell you. The key inventory event_params is a repeated record of key/value pairs. UNNEST it over a single day and count by key, including which value type each key carries: SELECT ep . key , COUNT (*) AS occurrences, COUNTIF(ep.value.string_value IS NOT NULL) AS h…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/logicalweb/find-every-custom-parameter-your-ga4-implementation-actually-sends-a-key-inventory-query-2pjp

## Related notes
- [[2026-11-23-ga4-bigquery-unnest-how-to-extract-eventparams-without-the-nulls-and-errors]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
- [[2026-09-07-subqueries-ctes-in-sql-what-they-are-and-when-to-use-each]]
- [[2026-02-24-stop-using-any-the-wrong-way-in-rails]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]

---
title: Calculate customer acquisition cost by channel from GA4 BigQuery data
date: '2026-12-06'
source: https://dev.to/logicalweb/calculate-customer-acquisition-cost-by-channel-from-ga4-bigquery-data-55od
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-03-03-sql-joins-window-functions-the-skills-that-separate-analysts-from-beginners]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
status: unread
---

> **TL;DR:** CAC by channel is a simple division — ad spend ÷ new customers — wrapped in two hard problems: defining "new customer" in event data, and getting ad spend into the same query as GA4. Both are solvable in BigQuery without…

## What’s new and why it matters
CAC by channel is a simple division — ad spend ÷ new customers — wrapped in two hard problems: defining "new customer" in event data, and getting ad spend into the same query as GA4. Both are solvable in BigQuery without a CDP. The definition used here: a new customer is a user_pseudo_id whose first purchase in the reporting period is treated as their acquisition, and the traffic source on that first purchase event is the acquisition channel. It's an approximation (see the caveats), but it's consistent, reproducible, and good enough to rank channels. Step 1: New customers by channel Find each…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/logicalweb/calculate-customer-acquisition-cost-by-channel-from-ga4-bigquery-data-55od

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-03-03-sql-joins-window-functions-the-skills-that-separate-analysts-from-beginners]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]

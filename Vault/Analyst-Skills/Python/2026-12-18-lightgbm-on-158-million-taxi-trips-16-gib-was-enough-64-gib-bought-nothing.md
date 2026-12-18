---
title: 'LightGBM on 158 million taxi trips: 16 GiB was enough, 64 GiB bought nothing'
date: '2026-12-18'
source: https://dev.to/thomasmetz/lightgbm-on-158-million-taxi-trips-16-gib-was-enough-64-gib-bought-nothing-5geh
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#tool'
related:
- '[[2026-06-24-i-am-not-a-developer-i-built-a-database-audit-script-with-deepseek-here-is-where-it-went-wrong]]'
- '[[2026-10-29-teaching-yourself-sql-when-your-job-is-ops]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]'
- '[[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]'
- '[[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]'
status: unread
---

> **TL;DR:** Gradient boosting on a big table sounds like a job for a big machine. I trained LightGBM on 158 million NYC taxi trips in sandboxes with 8, 16, 32 and 64 GiB of RAM and watched the memory every half second. 16 GiB was en…

## What’s new and why it matters
Gradient boosting on a big table sounds like a job for a big machine. I trained LightGBM on 158 million NYC taxi trips in sandboxes with 8, 16, 32 and 64 GiB of RAM and watched the memory every half second. 16 GiB was enough for all rows, 64 GiB bought nothing, and the 8 GiB sandbox could not train on the full data even with LightGBM's low-memory loader. The setup Data: 36 Parquet files of yellow-taxi trips, all of 2019, 2023 and 2024 (2.4 GB on disk). After filtering out zero fares and odd distances: 158,481,486 training rows and 1,599,896 holdout rows (1 % by hash). Task: predict the fare fr…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/thomasmetz/lightgbm-on-158-million-taxi-trips-16-gib-was-enough-64-gib-bought-nothing-5geh

## Related notes
- [[2026-06-24-i-am-not-a-developer-i-built-a-database-audit-script-with-deepseek-here-is-where-it-went-wrong]]
- [[2026-10-29-teaching-yourself-sql-when-your-job-is-ops]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]
- [[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]
- [[2026-07-22-the-backfill-pattern-adding-required-columns-without-downtime]]

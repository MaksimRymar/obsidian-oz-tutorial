---
title: Tackling Out-of-Order CDC Events with dbt and Parquet Merges
date: '2026-12-23'
source: https://dev.to/rahuldubey391/tackling-out-of-order-cdc-events-with-dbt-and-parquet-merges-aan
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-12-12-taming-streaming-cdc-how-to-build-micro-batch-pipelines-with-dbt-and-parquet]]'
- '[[2026-04-22-sql-set-operators-union-intersect-and-except-explained-simply]]'
- '[[2026-07-08-how-to-fix-local-market-data-gaps-after-crypto-api-websocket-drops]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-09-03-dbt-incremental-models-duplicate-rows-when-uniquekey-is-null-and-the-fix-is-off-by-default]]'
- '[[2026-06-24-why-i-run-ai-locally-instead-of-using-chatgpt-for-client-work]]'
status: unread
---

> **TL;DR:** Change Data Capture (CDC) streaming is brilliant for syncing real-time data lakes. But what happens when network blips or Kafka rebalances cause late-arriving events? 💥 If an UPDATE event arrives after a subsequent recor…

## What’s new and why it matters
Change Data Capture (CDC) streaming is brilliant for syncing real-time data lakes. But what happens when network blips or Kafka rebalances cause late-arriving events? 💥 If an UPDATE event arrives after a subsequent record, naive incremental runs can overwrite fresh data with stale records. Let's fix that with watermarked dbt incremental merges on top of raw Parquet files! 🧠 Why Monotonic LSN Ordering Matters In raw CDC pipelines, records provide two critical metadata fields: _cdc_emitted_at : Ingestion wall-clock timestamp. _cdc_lsn : Monotonically increasing Write-Ahead Log sequence number. I…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/rahuldubey391/tackling-out-of-order-cdc-events-with-dbt-and-parquet-merges-aan

## Related notes
- [[2026-12-12-taming-streaming-cdc-how-to-build-micro-batch-pipelines-with-dbt-and-parquet]]
- [[2026-04-22-sql-set-operators-union-intersect-and-except-explained-simply]]
- [[2026-07-08-how-to-fix-local-market-data-gaps-after-crypto-api-websocket-drops]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-09-03-dbt-incremental-models-duplicate-rows-when-uniquekey-is-null-and-the-fix-is-off-by-default]]
- [[2026-06-24-why-i-run-ai-locally-instead-of-using-chatgpt-for-client-work]]

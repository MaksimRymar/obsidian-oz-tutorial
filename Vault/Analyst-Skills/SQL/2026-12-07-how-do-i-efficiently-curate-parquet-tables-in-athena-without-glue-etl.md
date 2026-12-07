---
title: How do I efficiently curate Parquet tables in Athena without Glue ETL?
date: '2026-12-07'
source: https://dev.to/aniketsoni/how-do-i-efficiently-curate-parquet-tables-in-athena-without-glue-etl-an4
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-26-sql-taught-me-that-there-is-always-an-easier-way-to-do-things]]'
- '[[2026-06-08-running-real-sql-on-dynamodb-how-it-actually-works]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-08-24-aws-glue-deep-dive-crawlers-job-bookmarks-dynamicframes-spark-tuning]]'
- '[[2026-08-29-aws-s3-tables-s3-metadata-fully-managed-iceberg-on-object-storage]]'
- '[[2026-11-15-sql-vs-nosql-on-aws-aurora-rds-or-dynamodb]]'
status: unread
---

> **TL;DR:** Imagine a nightly job that writes thousands of small, uncompressed JSON files directly into an Amazon S3 bucket. As your analytics workload grows, you notice that queries in Amazon Athena are taking longer and costing mo…

## What’s new and why it matters
Imagine a nightly job that writes thousands of small, uncompressed JSON files directly into an Amazon S3 bucket. As your analytics workload grows, you notice that queries in Amazon Athena are taking longer and costing more because the engine must open and scan thousands of small objects to find the relevant data. You are paying for the overhead of metadata requests and suboptimal read patterns. This article explains how to use Athena CREATE TABLE AS SELECT (CTAS) and INSERT INTO statements to transform, partition, and convert these raw files into highly performant, columnar Parquet tables. By…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/aniketsoni/how-do-i-efficiently-curate-parquet-tables-in-athena-without-glue-etl-an4

## Related notes
- [[2026-08-26-sql-taught-me-that-there-is-always-an-easier-way-to-do-things]]
- [[2026-06-08-running-real-sql-on-dynamodb-how-it-actually-works]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-08-24-aws-glue-deep-dive-crawlers-job-bookmarks-dynamicframes-spark-tuning]]
- [[2026-08-29-aws-s3-tables-s3-metadata-fully-managed-iceberg-on-object-storage]]
- [[2026-11-15-sql-vs-nosql-on-aws-aurora-rds-or-dynamodb]]

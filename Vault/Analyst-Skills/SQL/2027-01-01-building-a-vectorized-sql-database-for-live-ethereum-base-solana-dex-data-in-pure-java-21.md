---
title: Building a Vectorized SQL Database for Live Ethereum, Base & Solana DEX Data
  in Pure Java 21
date: '2027-01-01'
source: https://dev.to/mandalmdlx/building-a-vectorized-sql-database-for-live-ethereum-base-solana-dex-data-in-pure-java-21-19e9
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-04-15-building-a-vectorized-sql-engine-from-scratch-in-c-no-dependencies]]'
- '[[2026-08-29-luadb-a-pure-lua-rdbms-engine-with-btrees-wal-and-postgres-wire-protocol]]'
- '[[2026-05-06-i-analyzed-10-million-records-in-47-seconds-using-python-duckdb-no-spark-no-cloud]]'
- '[[2026-12-28-is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-06-25-duckdb-for-data-engineering-in-process-olap-local-etl-parquet-first-workflows]]'
status: unread
---

> **TL;DR:** I wanted to see how far pure Java 21 (zero Spring, zero Netty, zero native JNI) could go for real-time financial time-series analytics inside a tiny 768 MB Docker container. What I built from scratch (TickDB): Storage: F…

## What’s new and why it matters
I wanted to see how far pure Java 21 (zero Spring, zero Netty, zero native JNI) could go for real-time financial time-series analytics inside a tiny 768 MB Docker container. What I built from scratch (TickDB): Storage: Framed CRC32 Write-Ahead Log (verified across a 100-SIGKILL crash test) -> SkipList Memtable + Bloom-filtered LSM SSTables -> immutable columnar .col segments (Delta + Dictionary + RLE) with row-group Zone Maps. Query Engine: Hand-written SQL lexer/parser + vectorized operator pipeline with Zone-Map pruning, differential-tested 30/30 queries against DuckDB. Live Ingestion: Multi…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mandalmdlx/building-a-vectorized-sql-database-for-live-ethereum-base-solana-dex-data-in-pure-java-21-19e9

## Related notes
- [[2026-04-15-building-a-vectorized-sql-engine-from-scratch-in-c-no-dependencies]]
- [[2026-08-29-luadb-a-pure-lua-rdbms-engine-with-btrees-wal-and-postgres-wire-protocol]]
- [[2026-05-06-i-analyzed-10-million-records-in-47-seconds-using-python-duckdb-no-spark-no-cloud]]
- [[2026-12-28-is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-06-25-duckdb-for-data-engineering-in-process-olap-local-etl-parquet-first-workflows]]

---
title: 'Running Embeddings Directly in BigQuery on 10K Documents: Where In-Warehouse
  Vector Search Shines'
date: '2026-12-30'
source: https://dev.to/ccman82/running-embeddings-directly-in-bigquery-on-10k-documents-where-in-warehouse-vector-search-shines-3ja0
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]'
- '[[2026-12-18-why-a-read-only-database-user-is-not-enough-when-connecting-ai-tools-to-sql]]'
- '[[2026-12-18-oracle-23ai-vector-search-ditching-a-separate-vector-db-for-semantic-search]]'
- '[[2026-06-29-bigquery-ml-train-predict-forecast-vector-search-entirely-in-sql]]'
- '[[2026-12-30-rag-without-running-a-vector-database-document-qa-with-rag-engine-serverless-mode-on-gcp]]'
status: unread
---

> **TL;DR:** Whenever a team asks for semantic search over product tickets or support logs that already live in BigQuery, the first instinct is usually to stand up an external ingestion job, chunk records in Python, and sync them to…

## What’s new and why it matters
Whenever a team asks for semantic search over product tickets or support logs that already live in BigQuery, the first instinct is usually to stand up an external ingestion job, chunk records in Python, and sync them to a separate vector database. For medium-sized enterprise tables (tens of thousands to a few million rows), keeping both embedding generation and VECTOR_SEARCH inside BigQuery eliminates an entire sync pipeline. Minimal SQL pattern without external glue code Once a Cloud Resource connection is linked to Vertex AI, generating embeddings and querying top-k neighbors stays pure Goog…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ccman82/running-embeddings-directly-in-bigquery-on-10k-documents-where-in-warehouse-vector-search-shines-3ja0

## Related notes
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]
- [[2026-12-18-why-a-read-only-database-user-is-not-enough-when-connecting-ai-tools-to-sql]]
- [[2026-12-18-oracle-23ai-vector-search-ditching-a-separate-vector-db-for-semantic-search]]
- [[2026-06-29-bigquery-ml-train-predict-forecast-vector-search-entirely-in-sql]]
- [[2026-12-30-rag-without-running-a-vector-database-document-qa-with-rag-engine-serverless-mode-on-gcp]]

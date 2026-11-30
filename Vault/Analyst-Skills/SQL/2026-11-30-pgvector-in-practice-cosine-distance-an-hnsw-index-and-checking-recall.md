---
title: 'pgvector in practice: cosine distance, an HNSW index, and checking recall'
date: '2026-11-30'
source: https://dev.to/danbasseda/pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall-4c1l
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]'
status: unread
---

> **TL;DR:** You add an HNSW index to your embeddings table, run a few questions, and the results look the same as before. Good news, right? Maybe. It can also mean the index never ran, or that your test was quietly comparing exact s…

## What’s new and why it matters
You add an HNSW index to your embeddings table, run a few questions, and the results look the same as before. Good news, right? Maybe. It can also mean the index never ran, or that your test was quietly comparing exact search against exact search. I ran into both of those while writing the PostgreSQL chapter of my book, on a small experiment table. This post walks through how I set up vector search with pgvector for a document Q&A system, why I keep exact search as the reference, and how I check recall without fooling myself. Pick the distance first, then the index The schema is simple. Each c…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/danbasseda/pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall-4c1l

## Related notes
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]

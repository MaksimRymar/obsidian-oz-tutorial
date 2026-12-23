---
title: 'Operating PostgreSQL under a RAG app: the indexes you already have, EXPLAIN,
  backups and monitoring'
date: '2026-12-23'
source: https://dev.to/danbasseda/operating-postgresql-under-a-rag-app-the-indexes-you-already-have-explain-backups-and-monitoring-2l8e
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#sql'
- '#tool'
related:
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
- '[[2026-06-05-i-got-tired-of-writing-the-same-history-table-boilerplate-so-i-built-a-postgres-extension]]'
- '[[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]'
- '[[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
status: unread
---

> **TL;DR:** Most RAG write-ups stop at the moment the answer comes back with citations. The database underneath gets one line: "store the embeddings in Postgres." But once the thing is running, somebody has to answer boring question…

## What’s new and why it matters
Most RAG write-ups stop at the moment the answer comes back with citations. The database underneath gets one line: "store the embeddings in Postgres." But once the thing is running, somebody has to answer boring questions. Is that index actually used? How long does this query take, and under what conditions? If the disk dies tonight, what do we restore, and has anyone ever tried? One chapter of my book is about exactly that. It isn't a PostgreSQL administration course. It's the short list of things I'd want in place before calling a small document Q&A system "operated" rather than "deployed".…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/danbasseda/operating-postgresql-under-a-rag-app-the-indexes-you-already-have-explain-backups-and-monitoring-2l8e

## Related notes
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]
- [[2026-06-05-i-got-tired-of-writing-the-same-history-table-boilerplate-so-i-built-a-postgres-extension]]
- [[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]
- [[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]

---
title: 'Oracle 23ai Vector Search: Ditching a Separate Vector DB for Semantic Search'
date: '2026-12-18'
source: https://dev.to/arvind_toorpu/oracle-23ai-vector-search-ditching-a-separate-vector-db-for-semantic-search-5754
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-09-07-like-in-sql-explained-for-beginners]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
status: unread
---

> **TL;DR:** A developer on my team spent two weeks standing up Pinecone next to our Oracle instance so a support-ticket search feature could do "find tickets like this one" instead of exact keyword matching. Provisioning, a sync job…

## What’s new and why it matters
A developer on my team spent two weeks standing up Pinecone next to our Oracle instance so a support-ticket search feature could do "find tickets like this one" instead of exact keyword matching. Provisioning, a sync job to keep embeddings current, a second place for credentials to leak, a second thing to patch. Then I found out Oracle 23ai already does this natively, in the same database that already held the tickets. We tore the whole side project out in an afternoon. That is the pitch for AI Vector Search in Oracle Database 23ai: a native VECTOR data type, distance functions, and approximat…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/arvind_toorpu/oracle-23ai-vector-search-ditching-a-separate-vector-db-for-semantic-search-5754

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-09-07-like-in-sql-explained-for-beginners]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]

---
title: How to rename a PostgreSQL column without breaking a rolling deploy
date: '2026-12-06'
source: https://dev.to/hpoyrazk/how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy-4kg4
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]'
- '[[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]'
- '[[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]'
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
status: unread
---

> **TL;DR:** Originally published on gregale.dev . I build Gregale, so read this as a vendor's page. This post was written with AI assistance. Don't use ALTER TABLE … RENAME COLUMN while an older app still uses the old name. During a…

## What’s new and why it matters
Originally published on gregale.dev . I build Gregale, so read this as a vendor's page. This post was written with AI assistance. Don't use ALTER TABLE … RENAME COLUMN while an older app still uses the old name. During a rolling deploy, both versions can be live at the same time. Add the new column first, keep the two names in sync, and remove the old column only after every old reader and allowed rollback target is gone. Gregale publishes this guide. The example moves a FastAPI app from display_name to full_name in one shared PostgreSQL database and keeps the API field name the same. 1. Add t…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/hpoyrazk/how-to-rename-a-postgresql-column-without-breaking-a-rolling-deploy-4kg4

## Related notes
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]
- [[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]
- [[2026-10-31-create-index-on-a-live-postgres-table-locks-writes-concurrently-fixes-that-if-you-keep-it-out-of-a-transaction]]
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]

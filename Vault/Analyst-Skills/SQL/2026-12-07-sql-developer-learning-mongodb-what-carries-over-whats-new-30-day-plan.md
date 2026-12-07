---
title: 'SQL developer learning MongoDB: what carries over, what''s new, 30-day plan'
date: '2026-12-07'
source: https://dev.to/switchbyskill/sql-developer-learning-mongodb-what-carries-over-whats-new-30-day-plan-5e4g
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-09-09-sql-joins]]'
- '[[2026-03-01-joins-and-windows-functions-in-sql]]'
- '[[2026-05-20-learning-sql-as-if-you-built-it-yourself]]'
- '[[2026-09-29-documentdb-0109-match-sort-limit-project-covered-by-index-scan]]'
- '[[2026-06-10-day-10-of-100-days-of-clickhouse-what-makes-clickhouse-sql-different]]'
status: unread
---

> **TL;DR:** What carries over SQL Concept MongoDB Equivalent How it works in MongoDB Tables → Collections A collection is a group of documents, analogous to a table. Collections are created implicitly when you first insert a documen…

## What’s new and why it matters
What carries over SQL Concept MongoDB Equivalent How it works in MongoDB Tables → Collections A collection is a group of documents, analogous to a table. Collections are created implicitly when you first insert a document, or explicitly with db.createCollection() . Rows → Documents Each row maps to a BSON document. Documents are JSON‑like, can have nested objects/arrays, and do not need to share the same schema. Primary Key → _id Every document has a unique _id field. If you don’t supply one, MongoDB generates an ObjectId. You can also use a custom value (e.g., a UUID). Indexes Indexes improve…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/switchbyskill/sql-developer-learning-mongodb-what-carries-over-whats-new-30-day-plan-5e4g

## Related notes
- [[2026-09-15-sql-joins-explained]]
- [[2026-09-09-sql-joins]]
- [[2026-03-01-joins-and-windows-functions-in-sql]]
- [[2026-05-20-learning-sql-as-if-you-built-it-yourself]]
- [[2026-09-29-documentdb-0109-match-sort-limit-project-covered-by-index-scan]]
- [[2026-06-10-day-10-of-100-days-of-clickhouse-what-makes-clickhouse-sql-different]]

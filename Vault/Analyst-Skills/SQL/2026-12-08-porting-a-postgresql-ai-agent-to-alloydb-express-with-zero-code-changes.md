---
title: Porting a PostgreSQL AI Agent to AlloyDB Express with Zero Code Changes
date: '2026-12-08'
source: https://dev.to/gde/porting-a-postgresql-ai-agent-to-alloydb-express-with-zero-code-changes-1men
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-21-sql-server-int-to-bigint-primary-key-four-ways-to-change-it-and-what-each-one-costs]]'
- '[[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]'
- '[[2026-10-24-why-do-database-indexes-slow-down-inserts-the-b-tree-page-split-dilemma]]'
- '[[2026-11-30-5-postgresql-indexing-mistakes-that-quietly-slow-down-queries]]'
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
status: unread
---

> **TL;DR:** Testing Row-Level Security, SKIP LOCKED queues, pgvector , and SQL-only ScaNN & Columnar Engine upgrades on PostgreSQL 18, without changing a single line of Python. TL;DR Is Google Cloud AlloyDB 100% wire- and ecosystem-…

## What’s new and why it matters
Testing Row-Level Security, SKIP LOCKED queues, pgvector , and SQL-only ScaNN & Columnar Engine upgrades on PostgreSQL 18, without changing a single line of Python. TL;DR Is Google Cloud AlloyDB 100% wire- and ecosystem-compatible with open-source PostgreSQL 18? Yes. Tested live on Google Cloud AlloyDB Express ( PostgreSQL 18.4 , europe-west2 , 1 vCPU / 4 GB RAM, $0 monthly free tier), a stateful Python AI agent + MCP v2 server using SQLAlchemy 2.0 , Alembic , psycopg v3 , pgvector , pg_trgm , Row-Level Security ( FORCE ROW LEVEL SECURITY ) , FOR UPDATE SKIP LOCKED , and rolling window SQL pas…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/gde/porting-a-postgresql-ai-agent-to-alloydb-express-with-zero-code-changes-1men

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-21-sql-server-int-to-bigint-primary-key-four-ways-to-change-it-and-what-each-one-costs]]
- [[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]
- [[2026-10-24-why-do-database-indexes-slow-down-inserts-the-b-tree-page-split-dilemma]]
- [[2026-11-30-5-postgresql-indexing-mistakes-that-quietly-slow-down-queries]]
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]

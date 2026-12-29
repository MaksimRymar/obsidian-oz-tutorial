---
title: 6 Production SQL Pitfalls Across 9 Databases (+ Free Triage Cheatsheet)
date: '2026-12-29'
source: https://dev.to/tan098/6-production-sql-pitfalls-i-caught-running-live-docker-ci-across-9-databases-free-triage-4ik8
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-oracle-ora-06545-error-causes-and-solutions-complete-guide]]'
- '[[2026-06-26-oracle-ora-01002-error-causes-and-solutions-complete-guide]]'
- '[[2026-07-01-ql-ai-database-solutions-building-a-text-to-sql-pipeline-you-can-actually-run]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-08-31-how-i-made-sql-run-inside-a-single-offline-html-file-no-wasm]]'
- '[[2026-12-19-your-seed-script-works-until-row-151-ohara-sql-servers-1000-row-limit-and-other-fixture-traps]]'
status: unread
---

> **TL;DR:** When an incident hits at 2 AM inside a restricted or air-gapped client network, you usually cannot install new SaaS monitoring agents - you are stuck with native CLI tools ( psql , sqlplus , sqlcmd , mysql , db2 , mongos…

## What’s new and why it matters
When an incident hits at 2 AM inside a restricted or air-gapped client network, you usually cannot install new SaaS monitoring agents - you are stuck with native CLI tools ( psql , sqlplus , sqlcmd , mysql , db2 , mongosh , redis-cli ) across whatever database version that system happens to run. While building an offline diagnostic and template suite across 9 database engines (split into modern/ and legacy/ tiers) and testing every script against real engines in Docker CI ( PostgreSQL 9.6/12/16, MySQL 5.6/5.7/8.4, MariaDB 10.1/10.5/11.4, SQL Server 2017-2022, Oracle XE 11g/18c/23ai, IBM Db2 12…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/tan098/6-production-sql-pitfalls-i-caught-running-live-docker-ci-across-9-databases-free-triage-4ik8

## Related notes
- [[2026-09-01-oracle-ora-06545-error-causes-and-solutions-complete-guide]]
- [[2026-06-26-oracle-ora-01002-error-causes-and-solutions-complete-guide]]
- [[2026-07-01-ql-ai-database-solutions-building-a-text-to-sql-pipeline-you-can-actually-run]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-08-31-how-i-made-sql-run-inside-a-single-offline-html-file-no-wasm]]
- [[2026-12-19-your-seed-script-works-until-row-151-ohara-sql-servers-1000-row-limit-and-other-fixture-traps]]

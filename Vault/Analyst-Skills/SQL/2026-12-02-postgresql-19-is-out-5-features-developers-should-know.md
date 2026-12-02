---
title: 'PostgreSQL 19 Is Out: 5 Features Developers Should Know'
date: '2026-12-02'
source: https://dev.to/refactorly/postgresql-19-is-out-5-features-developers-should-know-bmh
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-09-28-5-new-postgres-19-features-in-2026-and-2-that-got-pulled-before-release]]'
status: unread
---

> **TL;DR:** PostgreSQL 19 was released on November 19, 2026. The release notes are long and mostly written for DBAs. Below are the five changes I think matter most if you write application code, each one run on postgres:19 (PostgreS…

## What’s new and why it matters
PostgreSQL 19 was released on November 19, 2026. The release notes are long and mostly written for DBAs. Below are the five changes I think matter most if you write application code, each one run on postgres:19 (PostgreSQL 19.0) in Docker. Video version: 1. Get-or-create in one query: ON CONFLICT DO SELECT The classic "find this tag or create it" problem. Until now, DO NOTHING was the usual tool, but it has a catch: CREATE TABLE tags ( id serial PRIMARY KEY , name text UNIQUE ) ; INSERT INTO tags ( name ) VALUES ( 'python' ) ; -- Postgres 18 and earlier INSERT INTO tags ( name ) VALUES ( 'pyth…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/refactorly/postgresql-19-is-out-5-features-developers-should-know-bmh

## Related notes
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-09-28-5-new-postgres-19-features-in-2026-and-2-that-got-pulled-before-release]]

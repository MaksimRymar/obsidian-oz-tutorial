---
title: Three Roles Named _ro Can Read Zero of 1,917 Tables. Here Is Who Can Rewrite
  the Ledger.
date: '2026-12-17'
source: https://dev.to/soccerdream_ai/three-roles-named-ro-can-read-zero-of-1917-tables-here-is-who-can-rewrite-the-ledger-3629
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-28-how-i-stream-row-changes-out-of-sqlite-without-touching-the-app-reading-the-wal]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-10-01-a-postgresql-role-that-reads-the-schema-but-not-the-data-what-to-grant]]'
- '[[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]'
- '[[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
status: unread
---

> **TL;DR:** PostgreSQL has no read-only role type. A role is read-only only because of what it has been granted, what its rolconfig enforces, and what the objects' ACLs say. Names are documentation that nothing checks. I pulled the…

## What’s new and why it matters
PostgreSQL has no read-only role type. A role is read-only only because of what it has been granted, what its rolconfig enforces, and what the objects' ACLs say. Names are documentation that nothing checks. I pulled the complete privilege surface of production database soccerdream on 2026-12-17 at 13:04:36 CST, inside one REPEATABLE READ transaction (txid 1006415830, PostgreSQL 15.18). It has five login roles, 1,917 tables across seven schemas, 148 views, 828 sequences in public , and 361 functions in public . Three login roles are named *_ro . None of them can read a single table. Five roles,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/soccerdream_ai/three-roles-named-ro-can-read-zero-of-1917-tables-here-is-who-can-rewrite-the-ledger-3629

## Related notes
- [[2026-09-28-how-i-stream-row-changes-out-of-sqlite-without-touching-the-app-reading-the-wal]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-10-01-a-postgresql-role-that-reads-the-schema-but-not-the-data-what-to-grant]]
- [[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]
- [[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]

---
title: 'Oracle Database Free as a stateless PL/SQL engine for data stored in PostgreSQL:
  Swingbench without changing the application'
date: '2027-01-01'
source: https://dev.to/franckpachot/oracle-database-free-as-a-stateless-plsql-engine-for-data-stored-in-postgresql-swingbench-without-2if3
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#sql'
- '#support-analytics'
- '#tableau'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
- '[[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-10-08-your-postgres-id-columns-will-run-out-of-numbers-heres-a-10-second-check-and-the-trap-that-hides-it]]'
- '[[2026-12-30-opening-a-15-gb-sql-dump-without-an-editor-dying]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
status: unread
---

> **TL;DR:** In my SOUG presentation, 5 years ago, Can we run Oracle native applications on PostgreSQL, for free , I explored the idea of keeping an Oracle instance only for what the application needs from Oracle (PL/SQL, Oracle SQL…

## What’s new and why it matters
In my SOUG presentation, 5 years ago, Can we run Oracle native applications on PostgreSQL, for free , I explored the idea of keeping an Oracle instance only for what the application needs from Oracle (PL/SQL, Oracle SQL syntax and semantics, the JDBC/OCI protocol), while the data itself is stored in PostgreSQL. This article goes further with a complete, reproducible lab: the Swingbench Order Entry benchmark, with its stock PL/SQL package and its stock Java (JDBC) transactions, runs on Oracle Database Free, but all its tables are in PostgreSQL and accessed through the Oracle Database Gateway fo…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/franckpachot/oracle-database-free-as-a-stateless-plsql-engine-for-data-stored-in-postgresql-swingbench-without-2if3

## Related notes
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]
- [[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-10-08-your-postgres-id-columns-will-run-out-of-numbers-heres-a-10-second-check-and-the-trap-that-hides-it]]
- [[2026-12-30-opening-a-15-gb-sql-dump-without-an-editor-dying]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]

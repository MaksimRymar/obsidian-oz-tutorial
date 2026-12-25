---
title: Hybrid Read-Only Mode for PDBs in Oracle Database 23c
date: '2026-12-25'
source: https://dev.to/yuandatabase/hybrid-read-only-mode-for-pdbs-in-oracle-database-23c-3fn4
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-21-why-oracle-database-users-disappear-understanding-cdbusers-and-dbausers-in-oracle-19c]]'
- '[[2026-12-12-ora-01722-even-after-trim-check-for-a-non-breaking-space-u00a0]]'
- '[[2026-08-08-oracle-ora-02030-error-causes-and-solutions-complete-guide]]'
- '[[2026-07-25-build-a-cli-provider-health-probe-with-a-local-task-journal]]'
- '[[2026-10-14-subquery-vs-cte-in-sql-when-and-how-to-use-each]]'
status: unread
---

> **TL;DR:** Before Oracle Database 23c, a pluggable database (PDB) in a multitenant container database could open in read/write mode or read-only mode. The default was read/write. Oracle Database 23c introduced hybrid read-only mode…

## What’s new and why it matters
Before Oracle Database 23c, a pluggable database (PDB) in a multitenant container database could open in read/write mode or read-only mode. The default was read/write. Oracle Database 23c introduced hybrid read-only mode . In this mode, CDB common users can read and write in the PDB, while users local to the PDB can only read. This is useful during a PDB upgrade or maintenance window. Administrators connected as common users can update the PDB while local users can continue running read-only queries. Open a PDB in hybrid read-only mode SQL > alter pluggable database freepdb1 open hybrid read o…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/yuandatabase/hybrid-read-only-mode-for-pdbs-in-oracle-database-23c-3fn4

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-21-why-oracle-database-users-disappear-understanding-cdbusers-and-dbausers-in-oracle-19c]]
- [[2026-12-12-ora-01722-even-after-trim-check-for-a-non-breaking-space-u00a0]]
- [[2026-08-08-oracle-ora-02030-error-causes-and-solutions-complete-guide]]
- [[2026-07-25-build-a-cli-provider-health-probe-with-a-local-task-journal]]
- [[2026-10-14-subquery-vs-cte-in-sql-when-and-how-to-use-each]]

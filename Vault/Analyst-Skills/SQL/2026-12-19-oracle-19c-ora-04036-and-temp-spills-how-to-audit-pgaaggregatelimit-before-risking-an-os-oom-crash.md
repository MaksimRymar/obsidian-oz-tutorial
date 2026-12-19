---
title: 'Oracle 19c ORA-04036 and TEMP Spills: How to Audit PGA_AGGREGATE_LIMIT Before
  Risking an OS OOM Crash'
date: '2026-12-19'
source: https://dev.to/masterdatatraining/oracle-19c-ora-04036-and-temp-spills-how-to-audit-pgaaggregatelimit-before-risking-an-os-oom-1b7e
domain: SQL
relevance: 🟡
tags:
- '#career'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-16-test-a-linux-health-warning-without-filling-your-disk]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]'
- '[[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
status: unread
---

> **TL;DR:** During end-of-day reporting or batch ETL runs on Oracle 19c, few alerts create panic faster than: ORA-04036: PGA memory used by the instance exceeds PGA_AGGREGATE_LIMIT Right alongside it, active sessions start stalling…

## What’s new and why it matters
During end-of-day reporting or batch ETL runs on Oracle 19c, few alerts create panic faster than: ORA-04036: PGA memory used by the instance exceeds PGA_AGGREGATE_LIMIT Right alongside it, active sessions start stalling on direct path read temp and direct path write temp , and someone inevitably proposes the fastest-sounding shortcut: "Just set PGA_AGGREGATE_LIMIT = 0 so Oracle stops killing our batch jobs." That shortcut can turn a single failed report into a full database outage. Setting PGA_AGGREGATE_LIMIT = 0 removes Oracle's hard memory ceiling. If an unbounded PL/SQL BULK COLLECT (withou…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/masterdatatraining/oracle-19c-ora-04036-and-temp-spills-how-to-audit-pgaaggregatelimit-before-risking-an-os-oom-1b7e

## Related notes
- [[2026-11-16-test-a-linux-health-warning-without-filling-your-disk]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]
- [[2026-08-21-null-in-sql-why-null-finds-nothing-and-what-to-write-instead]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]

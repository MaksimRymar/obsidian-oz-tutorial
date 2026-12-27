---
title: Find and Delete Duplicate Rows in SQL (PostgreSQL, MySQL & SQL Server)
date: '2026-12-27'
source: https://dev.to/deskcheatsheet/find-and-delete-duplicate-rows-in-sql-postgresql-mysql-sql-server-3j91
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-05-11-postgresql-sql-cheat-sheet-clause-order-joins-aggregates-windows]]'
- '[[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-03-12-sql-join-tutorial-inner-left-right-full-outer-explained]]'
- '[[2026-06-02-5-sql-queries-developers-always-have-to-look-up-with-copy-paste-answers]]'
status: unread
---

> **TL;DR:** Duplicate rows corrupt analytical reporting, inflate storage costs, and violate database constraints. This comprehensive reference explains how to identify and safely eliminate redundant entries across PostgreSQL 18, MyS…

## What’s new and why it matters
Duplicate rows corrupt analytical reporting, inflate storage costs, and violate database constraints. This comprehensive reference explains how to identify and safely eliminate redundant entries across PostgreSQL 18, MySQL 9.x, and SQL Server 2025. Quick Reference Cheat Sheet Database System Method to Find Duplicates Method to Delete Duplicates PostgreSQL SELECT col, COUNT(*) FROM t GROUP BY col HAVING COUNT(*) > 1 DELETE FROM t WHERE ctid IN (SELECT ctid FROM (SELECT ctid, ROW_NUMBER() OVER (PARTITION BY col ORDER BY ctid) rn FROM t) s WHERE rn > 1) MySQL SELECT col, COUNT(*) FROM t GROUP BY…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/deskcheatsheet/find-and-delete-duplicate-rows-in-sql-postgresql-mysql-sql-server-3j91

## Related notes
- [[2026-05-11-postgresql-sql-cheat-sheet-clause-order-joins-aggregates-windows]]
- [[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-03-12-sql-join-tutorial-inner-left-right-full-outer-explained]]
- [[2026-06-02-5-sql-queries-developers-always-have-to-look-up-with-copy-paste-answers]]

---
title: 'SQL NULL Handling Cheat Sheet: COALESCE, NULLIF & IS DISTINCT FROM'
date: '2026-12-28'
source: https://dev.to/deskcheatsheet/sql-null-handling-cheat-sheet-coalesce-nullif-is-distinct-from-4loe
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]'
- '[[2026-07-27-sql-select-null-a-complete-guide-to-handling-missing-data-in-sql]]'
- '[[2026-09-06-when-sql-has-nothing-to-say-understanding-nulls]]'
- '[[2026-04-19-sql-deep-dive-subqueries-vs-ctes-which-one-should-you-use]]'
- '[[2026-06-20-oracle-ora-00937-error-causes-and-solutions-complete-guide]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
status: unread
---

> **TL;DR:** Handling missing data requires a firm grasp of SQL three-valued logic, where comparisons can return TRUE, FALSE, or UNKNOWN. This guide provides the tools to replace, compare, and filter NULL values effectively across mo…

## What’s new and why it matters
Handling missing data requires a firm grasp of SQL three-valued logic, where comparisons can return TRUE, FALSE, or UNKNOWN. This guide provides the tools to replace, compare, and filter NULL values effectively across modern database engines. Quick Reference Cheat Sheet Function / Operator Purpose Returns NULL if... COALESCE(a, b) Returns first non-NULL value All inputs are NULL NULLIF(a, b) Returns NULL if a equals b a equals b IS NULL Checks if value is missing Value is NULL IS NOT NULL Checks if value exists Value is NOT NULL IS DISTINCT FROM Non-null-aware equality check Arguments are equa…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/deskcheatsheet/sql-null-handling-cheat-sheet-coalesce-nullif-is-distinct-from-4loe

## Related notes
- [[2026-06-19-oracle-ora-00934-error-causes-and-solutions-complete-guide]]
- [[2026-07-27-sql-select-null-a-complete-guide-to-handling-missing-data-in-sql]]
- [[2026-09-06-when-sql-has-nothing-to-say-understanding-nulls]]
- [[2026-04-19-sql-deep-dive-subqueries-vs-ctes-which-one-should-you-use]]
- [[2026-06-20-oracle-ora-00937-error-causes-and-solutions-complete-guide]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]

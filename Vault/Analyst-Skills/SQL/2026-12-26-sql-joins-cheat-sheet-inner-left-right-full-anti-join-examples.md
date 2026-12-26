---
title: 'SQL JOINs Cheat Sheet: INNER, LEFT, RIGHT, FULL & Anti-Join Examples'
date: '2026-12-26'
source: https://dev.to/deskcheatsheet/sql-joins-cheat-sheet-inner-left-right-full-anti-join-examples-422m
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tableau'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-09-09-sql-joins]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
status: unread
---

> **TL;DR:** SQL joins combine rows from two or more tables using a shared key defined in an ON clause so you can enrich records, audit missing links, or reconcile datasets in a single query. Use this desk reference to copy exact syn…

## What’s new and why it matters
SQL joins combine rows from two or more tables using a shared key defined in an ON clause so you can enrich records, audit missing links, or reconcile datasets in a single query. Use this desk reference to copy exact syntax for INNER JOIN , LEFT JOIN , RIGHT JOIN , FULL OUTER JOIN , and anti-joins without guessing which rows survive. SQL JOIN Quick-Reference Matrix Join Type SQL Pattern Rows Returned Unmatched Values Best Use Case INNER JOIN FROM a INNER JOIN b ON a.id = b.a_id Matching rows from both tables only None Strict relationships (orders with users) LEFT JOIN FROM a LEFT JOIN b ON a.i…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/deskcheatsheet/sql-joins-cheat-sheet-inner-left-right-full-anti-join-examples-422m

## Related notes
- [[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-09-09-sql-joins]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]

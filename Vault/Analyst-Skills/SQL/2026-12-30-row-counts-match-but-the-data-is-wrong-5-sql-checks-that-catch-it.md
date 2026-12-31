---
title: 'Row counts match, but the data is wrong: 5 SQL checks that catch it'
date: '2026-12-30'
source: https://dev.to/quorlytic/row-counts-match-but-the-data-is-wrong-5-sql-checks-that-catch-it-25a1
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
status: unread
---

> **TL;DR:** A load finishes. The job is green. The source has six orders, the warehouse has six orders, and everyone moves on. The source adds up to 1,510. The warehouse adds up to 690. Matching row counts only tell you that two num…

## What’s new and why it matters
A load finishes. The job is green. The source has six orders, the warehouse has six orders, and everyone moves on. The source adds up to 1,510. The warehouse adds up to 690. Matching row counts only tell you that two numbers are equal. A missing row and a duplicated row cancel each other out, and the check still passes. This post builds that exact failure in a small dataset, then finds it with five queries you can adapt to your own tables. The setup The examples run on SQLite, so you can try them without a warehouse. The queries use plain SQL and should need little or no change elsewhere. CREA…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/quorlytic/row-counts-match-but-the-data-is-wrong-5-sql-checks-that-catch-it-25a1

## Related notes
- [[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]

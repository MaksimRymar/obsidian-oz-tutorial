---
title: When the dashboard, SQL, and business metric disagree
date: '2026-12-29'
source: https://dev.to/ulugbek_medetov/when-the-dashboard-sql-and-business-metric-disagree-2hkc
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-10-21-free-sql-practice-why-sumdistinct-doesnt-fix-inflated-payment-totals]]'
- '[[2026-11-25-catch-a-many-to-many-join-before-julius-ai-charts-the-wrong-revenue]]'
- '[[2026-11-19-5-sql-traps-that-sink-data-engineering-interviews-with-runnable-examples]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
status: unread
---

> **TL;DR:** AI disclosure: This original educational exercise was written by an AI assistant under the account owner's direction. The example is fictional and all SQL results were checked against the supplied dataset. A team wants t…

## What’s new and why it matters
AI disclosure: This original educational exercise was written by an AI assistant under the account owner's direction. The example is fictional and all SQL results were checked against the supplied dataset. A team wants to report the merchandise value of orders that have at least one dispatch record. The dashboard says $370 . Each qualifying order should contribute its merchandise value once. Here is a complete SQLite fixture to recreate the example in a fresh database: CREATE TABLE orders ( order_id INTEGER PRIMARY KEY , merchandise_cents INTEGER NOT NULL ) ; INSERT INTO orders VALUES ( 101 ,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/ulugbek_medetov/when-the-dashboard-sql-and-business-metric-disagree-2hkc

## Related notes
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-10-21-free-sql-practice-why-sumdistinct-doesnt-fix-inflated-payment-totals]]
- [[2026-11-25-catch-a-many-to-many-join-before-julius-ai-charts-the-wrong-revenue]]
- [[2026-11-19-5-sql-traps-that-sink-data-engineering-interviews-with-runnable-examples]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]

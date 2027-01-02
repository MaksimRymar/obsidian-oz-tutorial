---
title: The SQL join that turned a 10% refund rate into 26%
date: '2027-01-02'
source: https://dev.to/classifyre/the-sql-join-that-turned-a-10-refund-rate-into-26-3okl
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-12-31-gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams]]'
- '[[2026-08-27-i-gave-an-llm-the-keys-to-a-multi-tenant-database]]'
- '[[2026-12-13-the-silent-sql-bug-that-inflates-revenue-in-almost-every-warehouse]]'
- '[[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
status: unread
---

> **TL;DR:** This query runs without an error, returns one clean row, and is wrong: SELECT sum ( l . net ) AS revenue , sum ( r . amount ) AS refunds , round ( 100.0 * sum ( r . amount ) / sum ( l . net ) , 1 ) AS refund_pct FROM ord…

## What’s new and why it matters
This query runs without an error, returns one clean row, and is wrong: SELECT sum ( l . net ) AS revenue , sum ( r . amount ) AS refunds , round ( 100.0 * sum ( r . amount ) / sum ( l . net ) , 1 ) AS refund_pct FROM order_lines l LEFT JOIN refunds r USING ( order_id ) ; revenue refunds refund_pct 1000.00 260.00 26.0 The refunds table contains 100.00, not 260.00. The real rate is 10%. What happened Here is all the data, so you can follow it by hand: CREATE TABLE order_lines ( order_id INT , line INT , net DECIMAL ( 10 , 2 ) ) ; INSERT INTO order_lines VALUES ( 1 , 1 , 100 ) , ( 1 , 2 , 50 ) ,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/classifyre/the-sql-join-that-turned-a-10-refund-rate-into-26-3okl

## Related notes
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-12-31-gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams]]
- [[2026-08-27-i-gave-an-llm-the-keys-to-a-multi-tenant-database]]
- [[2026-12-13-the-silent-sql-bug-that-inflates-revenue-in-almost-every-warehouse]]
- [[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]

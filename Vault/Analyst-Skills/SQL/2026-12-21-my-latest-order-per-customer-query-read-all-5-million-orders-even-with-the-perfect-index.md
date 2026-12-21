---
title: My "latest order per customer" query read all 5 million orders, even with the
  perfect index
date: '2026-12-21'
source: https://dev.to/muhammad_adnan_61b78b9816/my-latest-order-per-customer-query-read-all-5-million-orders-even-with-the-perfect-index-37a7
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-12-21-you-dont-need-an-orm-you-need-to-learn-sql]]'
- '[[2026-11-09-my-latest-20-issues-query-read-200000-rows-even-with-an-index-on-projectid]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
- '[[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]'
- '[[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]'
status: unread
---

> **TL;DR:** "Show each customer with their most recent order" is one of the most common queries in a backend. The idiomatic Postgres answer is DISTINCT ON : SELECT DISTINCT ON ( customer_id ) customer_id , id , total_cents , created…

## What’s new and why it matters
"Show each customer with their most recent order" is one of the most common queries in a backend. The idiomatic Postgres answer is DISTINCT ON : SELECT DISTINCT ON ( customer_id ) customer_id , id , total_cents , created_at FROM orders ORDER BY customer_id , created_at DESC ; It's short and correct. I measured it against the other common way to write it, a LATERAL join with LIMIT 1 , and the difference was 7 seconds versus 0.4. The setup PostgreSQL 16, default work_mem (4 MB), parallel workers off so both queries use one process. 100,000 customers and 5,000,000 orders (about 50 each, 287 MB of…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/muhammad_adnan_61b78b9816/my-latest-order-per-customer-query-read-all-5-million-orders-even-with-the-perfect-index-37a7

## Related notes
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-12-21-you-dont-need-an-orm-you-need-to-learn-sql]]
- [[2026-11-09-my-latest-20-issues-query-read-200000-rows-even-with-an-index-on-projectid]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]
- [[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]
- [[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]

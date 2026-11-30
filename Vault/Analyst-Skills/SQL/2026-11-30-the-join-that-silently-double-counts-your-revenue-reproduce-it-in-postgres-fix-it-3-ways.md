---
title: The join that silently double-counts your revenue (reproduce it in Postgres,
  fix it 3 ways)
date: '2026-11-30'
source: https://dev.to/factqlai/the-join-that-silently-double-counts-your-revenue-reproduce-it-in-postgres-fix-it-3-ways-4lk6
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-11-04-pandas-merge-returned-more-rows-than-you-started-with-catch-duplicate-keys-with-validate]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-09-08-one-cell-many-values-when-a-column-holds-a-list]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** You run "revenue by category". The table looks fine. Then someone adds up the rows and gets twice your actual revenue. Nothing errored. Every row is correct on its own. The total is still wrong, and the cause is one join…

## What’s new and why it matters
You run "revenue by category". The table looks fine. Then someone adds up the rows and gets twice your actual revenue. Nothing errored. Every row is correct on its own. The total is still wrong, and the cause is one join. Here is the whole problem in four products. Every query below was run on PostgreSQL 16, and the output is copied from that run. The setup CREATE TABLE products ( id int PRIMARY KEY , name text NOT NULL ) ; CREATE TABLE product_categories ( product_id int REFERENCES products ( id ) , category text NOT NULL , PRIMARY KEY ( product_id , category ) ) ; CREATE TABLE order_items (…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/factqlai/the-join-that-silently-double-counts-your-revenue-reproduce-it-in-postgres-fix-it-3-ways-4lk6

## Related notes
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-11-04-pandas-merge-returned-more-rows-than-you-started-with-catch-duplicate-keys-with-validate]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-09-08-one-cell-many-values-when-a-column-holds-a-list]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]

---
title: Adding NULLS LAST to my "top rated" query made it skip the index and take 330
  ms instead of 0.02
date: '2026-12-28'
source: https://dev.to/muhammad_adnan_61b78b9816/adding-nulls-last-to-my-top-rated-query-made-it-skip-the-index-and-take-330-ms-instead-of-002-37cn
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-11-30-5-postgresql-indexing-mistakes-that-quietly-slow-down-queries]]'
- '[[2026-12-21-you-dont-need-an-orm-you-need-to-learn-sql]]'
- '[[2026-11-19-the-same-query-went-from-007-ms-to-151-ms-on-its-6th-run-because-postgres-switched-to-a-generic-plan]]'
- '[[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
status: unread
---

> **TL;DR:** A "top rated products" list, with an index on rating : CREATE INDEX products_rating_idx ON products ( rating ) ; SELECT id , name , rating FROM products ORDER BY rating DESC LIMIT 20 ; It's instant. It also shows the wro…

## What’s new and why it matters
A "top rated products" list, with an index on rating : CREATE INDEX products_rating_idx ON products ( rating ) ; SELECT id , name , rating FROM products ORDER BY rating DESC LIMIT 20 ; It's instant. It also shows the wrong products: in Postgres, DESC sorts NULLs first , so every product with no reviews yet lands at the top. On my test table, the first five rows of that query all had rating = NULL. The obvious fix is one more word: SELECT id , name , rating FROM products ORDER BY rating DESC NULLS LAST LIMIT 20 ; The results were right, and the query went from 0.02 ms to 330 ms. The setup Postg…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/muhammad_adnan_61b78b9816/adding-nulls-last-to-my-top-rated-query-made-it-skip-the-index-and-take-330-ms-instead-of-002-37cn

## Related notes
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-11-30-5-postgresql-indexing-mistakes-that-quietly-slow-down-queries]]
- [[2026-12-21-you-dont-need-an-orm-you-need-to-learn-sql]]
- [[2026-11-19-the-same-query-went-from-007-ms-to-151-ms-on-its-6th-run-because-postgres-switched-to-a-generic-plan]]
- [[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]

---
title: Why PostgreSQL OFFSET Pagination Gets Slow and How to Fix It in Django
date: '2026-12-06'
source: https://dev.to/sizan_mahmud0_e7c3fd0cb68/why-postgresql-offset-pagination-gets-slow-and-how-to-fix-it-in-django-25oj
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-07-04-database-indexing-and-query-optimization-for-python-developers]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
- '[[2026-07-09-stop-using-offset-for-pagination-switching-to-cursor-based-filtering-for-massive-datasets]]'
- '[[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]'
- '[[2026-11-12-stop-using-offset-for-pagination-keyset-pagination-is-10000x-faster-on-deep-pages]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
status: unread
---

> **TL;DR:** Illustrative example. The numbers are made up to show the pattern, not benchmarks. A list page that's instant on page 1 and takes seconds on page 40,000 is almost always OFFSET pagination. Here's what's happening and how…

## What’s new and why it matters
Illustrative example. The numbers are made up to show the pattern, not benchmarks. A list page that's instant on page 1 and takes seconds on page 40,000 is almost always OFFSET pagination. Here's what's happening and how to fix it. The symptom paginator = Paginator ( Order . objects . order_by ( "-created_at" ) , 20 ) page = paginator . get_page ( request . GET . get ( "page" ) ) Page 1 is instant. A deep page hangs. The query is correct and an index exists. The evidence EXPLAIN ( ANALYZE , BUFFERS ) SELECT id , customer_id , total , created_at FROM orders_order ORDER BY created_at DESC , id D…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/sizan_mahmud0_e7c3fd0cb68/why-postgresql-offset-pagination-gets-slow-and-how-to-fix-it-in-django-25oj

## Related notes
- [[2026-07-04-database-indexing-and-query-optimization-for-python-developers]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]
- [[2026-07-09-stop-using-offset-for-pagination-switching-to-cursor-based-filtering-for-massive-datasets]]
- [[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]
- [[2026-11-12-stop-using-offset-for-pagination-keyset-pagination-is-10000x-faster-on-deep-pages]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]

---
title: Offset pagination breaks at scale; cursors don't
date: '2026-12-15'
source: https://dev.to/ayushwing/offset-pagination-breaks-at-scale-cursors-dont-26b1
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-10-22-why-offset-pagination-is-killing-your-postgresql-queries-and-how-to-implement-keyset-pagination-in-nodejs]]'
- '[[2026-11-12-stop-using-offset-for-pagination-keyset-pagination-is-10000x-faster-on-deep-pages]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-12-07-sql-server-pagination-offset-fetch-vs-keyset-paging]]'
- '[[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]'
- '[[2026-09-23-cursor-pagination-vs-offset-pagination-which-one-should-you-use]]'
status: unread
---

> **TL;DR:** Every API with a list endpoint starts with the same pagination: SELECT * FROM orders ORDER BY created_at DESC LIMIT 20 OFFSET 40 ; It's easy, every framework supports it, and ?page=3 is easy for clients. It works well fo…

## What’s new and why it matters
Every API with a list endpoint starts with the same pagination: SELECT * FROM orders ORDER BY created_at DESC LIMIT 20 OFFSET 40 ; It's easy, every framework supports it, and ?page=3 is easy for clients. It works well for small tables and early pages. Then two things happen as data grows. It gets slower with every page. To return rows 10,001 to 10,020, the database reads (and sorts, or walks an index over) 10,020 rows and throws away 10,000 of them . Page 1 takes milliseconds; page 500 can take seconds. Crawlers and "export everything" scripts that walk every page make it quadratic overall. It…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ayushwing/offset-pagination-breaks-at-scale-cursors-dont-26b1

## Related notes
- [[2026-10-22-why-offset-pagination-is-killing-your-postgresql-queries-and-how-to-implement-keyset-pagination-in-nodejs]]
- [[2026-11-12-stop-using-offset-for-pagination-keyset-pagination-is-10000x-faster-on-deep-pages]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-12-07-sql-server-pagination-offset-fetch-vs-keyset-paging]]
- [[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]
- [[2026-09-23-cursor-pagination-vs-offset-pagination-which-one-should-you-use]]

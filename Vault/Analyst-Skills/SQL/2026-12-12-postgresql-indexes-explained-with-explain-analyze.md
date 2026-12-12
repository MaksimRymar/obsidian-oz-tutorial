---
title: PostgreSQL indexes explained with EXPLAIN ANALYZE
date: '2026-12-12'
source: https://dev.to/duong_vu_849ad2e23c665cff/postgresql-indexes-explained-with-explain-analyze-558l
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
- '[[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]'
- '[[2026-11-19-the-same-query-went-from-007-ms-to-151-ms-on-its-6th-run-because-postgres-switched-to-a-generic-plan]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-28-gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
status: unread
---

> **TL;DR:** Originally published at Shipped Code . An orders list that opened instantly in the first month often gets slower every week after that. The query has not changed, but the table now has a million rows, and PostgreSQL read…

## What’s new and why it matters
Originally published at Shipped Code . An orders list that opened instantly in the first month often gets slower every week after that. The query has not changed, but the table now has a million rows, and PostgreSQL reads all of them to find the few you asked for. The usual fix is an index on the columns the query filters or sorts by, as long as the condition keeps only a small share of the rows. You then check it with EXPLAIN ANALYZE : the plan should change from Seq Scan to an index-based scan, and the actual time should drop. TL;DR. After this post you will be able to: read an EXPLAIN (ANAL…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/duong_vu_849ad2e23c665cff/postgresql-indexes-explained-with-explain-analyze-558l

## Related notes
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]
- [[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]
- [[2026-11-19-the-same-query-went-from-007-ms-to-151-ms-on-its-6th-run-because-postgres-switched-to-a-generic-plan]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-28-gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]

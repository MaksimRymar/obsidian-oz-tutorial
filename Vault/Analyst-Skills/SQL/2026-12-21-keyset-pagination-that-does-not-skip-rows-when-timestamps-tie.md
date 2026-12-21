---
title: Keyset Pagination That Does Not Skip Rows When Timestamps Tie
date: '2026-12-21'
source: https://dev.to/jadeitesourcing/keyset-pagination-that-does-not-skip-rows-when-timestamps-tie-2npm
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]'
- '[[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]'
- '[[2026-12-17-offset-pagination-lies-when-the-rows-move]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-10-22-why-offset-pagination-is-killing-your-postgresql-queries-and-how-to-implement-keyset-pagination-in-nodejs]]'
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
status: unread
---

> **TL;DR:** The admin list showed twenty orders per page. Someone exported the last month and found six orders missing from the report, then three listed twice. Nothing had been deleted. The cause was a page query ordered by created…

## What’s new and why it matters
The admin list showed twenty orders per page. Someone exported the last month and found six orders missing from the report, then three listed twice. Nothing had been deleted. The cause was a page query ordered by created_at , paging with OFFSET , while two hundred orders had arrived in the same second during a promotion. Why offset fails even without inserts OFFSET 20 means "skip the first twenty rows of this query result". If the sort column has ties, the database is free to order those ties differently between two calls. Page two can start in the middle of a tie group that page one already s…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jadeitesourcing/keyset-pagination-that-does-not-skip-rows-when-timestamps-tie-2npm

## Related notes
- [[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]
- [[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]
- [[2026-12-17-offset-pagination-lies-when-the-rows-move]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-10-22-why-offset-pagination-is-killing-your-postgresql-queries-and-how-to-implement-keyset-pagination-in-nodejs]]
- [[2026-12-19-sql-window-functions-explained-by-example]]

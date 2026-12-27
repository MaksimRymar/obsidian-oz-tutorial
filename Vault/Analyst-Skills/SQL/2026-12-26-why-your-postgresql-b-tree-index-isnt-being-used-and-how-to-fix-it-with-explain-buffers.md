---
title: Why Your PostgreSQL B-Tree Index Isn't Being Used (And How to Fix It with EXPLAIN
  BUFFERS)
date: '2026-12-26'
source: https://medium.com/@support.devscampus/why-your-postgresql-b-tree-index-isnt-being-used-and-how-to-fix-it-with-explain-buffers-9c3eb455a288?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tutorial'
related:
- '[[2026-12-20-postgresql-not-using-your-index-6-reasons-and-how-to-fix-each-one]]'
- '[[2026-12-09-how-to-find-and-fix-a-slow-postgresql-query-with-explain-analyze]]'
- '[[2026-11-12-5-reasons-your-sql-index-is-being-ignored-and-how-to-fix-them]]'
- '[[2026-06-01-beyond-the-index-what-to-do-when-a-covered-index-still-sluggishly-fails]]'
- '[[2026-12-26-before-you-add-an-index-reading-explain-analyze-on-a-slow-query]]'
- '[[2026-12-11-postgresql-index-is-not-used-reading-explain-analyze-for-a-slow-query]]'
status: unread
---

> **TL;DR:** Every backend engineer hits this moment: you add an index to a slow PostgreSQL table, re-run the query, and EXPLAIN ANALYZE still shows a… Continue reading on Medium »

## What’s new and why it matters
Every backend engineer hits this moment: you add an index to a slow PostgreSQL table, re-run the query, and EXPLAIN ANALYZE still shows a… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@support.devscampus/why-your-postgresql-b-tree-index-isnt-being-used-and-how-to-fix-it-with-explain-buffers-9c3eb455a288?source=rss------sql-5

## Related notes
- [[2026-12-20-postgresql-not-using-your-index-6-reasons-and-how-to-fix-each-one]]
- [[2026-12-09-how-to-find-and-fix-a-slow-postgresql-query-with-explain-analyze]]
- [[2026-11-12-5-reasons-your-sql-index-is-being-ignored-and-how-to-fix-them]]
- [[2026-06-01-beyond-the-index-what-to-do-when-a-covered-index-still-sluggishly-fails]]
- [[2026-12-26-before-you-add-an-index-reading-explain-analyze-on-a-slow-query]]
- [[2026-12-11-postgresql-index-is-not-used-reading-explain-analyze-for-a-slow-query]]

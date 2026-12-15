---
title: 'ALTER COLUMN TYPE: when it rewrites the table, and the cases that skip it'
date: '2026-12-15'
source: https://dev.to/yamenebrahim/alter-column-type-when-it-rewrites-the-table-and-the-cases-that-skip-it-2do0
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-15-sql-joins-explained]]'
status: unread
---

> **TL;DR:** Changing a column's type looks like the safest migration in the file. It changes no rows on purpose, it has no constraint to validate, and it is one line: ALTER TABLE orders ALTER COLUMN customer_id SET DATA TYPE bigint…

## What’s new and why it matters
Changing a column's type looks like the safest migration in the file. It changes no rows on purpose, it has no constraint to validate, and it is one line: ALTER TABLE orders ALTER COLUMN customer_id SET DATA TYPE bigint ; On a large table it rewrites the whole table and every index on it, under an ACCESS EXCLUSIVE lock, so reads and writes both wait for the copy. There is no NOT VALID trick for this one. What the documentation says The ALTER TABLE page is blunt about the normal case: "Changing the type of an existing column will normally cause the entire table and its indexes to be rewritten."…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/yamenebrahim/alter-column-type-when-it-rewrites-the-table-and-the-cases-that-skip-it-2do0

## Related notes
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-10-01-adding-a-not-null-column-to-a-large-postgresql-table-constant-default-backfill-or-not-valid]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-15-sql-joins-explained]]

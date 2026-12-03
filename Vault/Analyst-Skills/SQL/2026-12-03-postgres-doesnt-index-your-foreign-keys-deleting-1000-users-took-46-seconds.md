---
title: 'Postgres Doesn''t Index Your Foreign Keys: Deleting 1,000 Users Took 46 Seconds'
date: '2026-12-03'
source: https://dev.to/refactorly/postgres-doesnt-index-your-foreign-keys-deleting-1000-users-took-46-seconds-529b
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-11-09-database-indexing-101-how-to-stop-slow-sql-queries-before-they-kill-your-app]]'
status: unread
---

> **TL;DR:** Most developers assume a foreign key comes with an index. In PostgreSQL it doesn't: Postgres automatically indexes primary keys and unique constraints, but not the referencing column of a foreign key . I measured what th…

## What’s new and why it matters
Most developers assume a foreign key comes with an index. In PostgreSQL it doesn't: Postgres automatically indexes primary keys and unique constraints, but not the referencing column of a foreign key . I measured what that costs on PostgreSQL 17.7 with 100,000 users and 2,000,000 orders. The short version: deleting 1,000 users took 46.4 seconds without the index and 22 milliseconds with it. Prefer video? Here’s the 3-minute version: The setup A completely normal schema: CREATE TABLE users ( id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY , email text NOT NULL ) ; CREATE TABLE orders ( id bi…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/refactorly/postgres-doesnt-index-your-foreign-keys-deleting-1000-users-took-46-seconds-529b

## Related notes
- [[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-11-23-5-mysql-explain-signals-that-tell-you-exactly-why-your-query-is-slow]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-11-09-database-indexing-101-how-to-stop-slow-sql-queries-before-they-kill-your-app]]

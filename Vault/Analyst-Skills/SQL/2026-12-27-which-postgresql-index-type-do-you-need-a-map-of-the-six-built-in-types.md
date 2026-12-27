---
title: Which PostgreSQL index type do you need? A map of the six built-in types
date: '2026-12-27'
source: https://dev.to/mehmetakar/which-postgresql-index-type-do-you-need-a-map-of-the-six-built-in-types-1og5
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-11-28-gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
status: unread
---

> **TL;DR:** Most people who search for "postgres index types" already have a query that is slow, and they want to know whether the index they created is the wrong kind. That is a good reason to check first. CREATE INDEX makes a B-tr…

## What’s new and why it matters
Most people who search for "postgres index types" already have a query that is slow, and they want to know whether the index they created is the wrong kind. That is a good reason to check first. CREATE INDEX makes a B-tree unless you say otherwise, and a B-tree is the right answer for most columns. The other five exist for particular operators and data shapes. This is a map of what the PostgreSQL documentation says each type is for. It does not measure speed. Test on your own data before you pick one. The default: B-tree If you run CREATE INDEX without a method, you get a B-tree. The documenta…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mehmetakar/which-postgresql-index-type-do-you-need-a-map-of-the-six-built-in-types-1og5

## Related notes
- [[2026-11-28-gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]

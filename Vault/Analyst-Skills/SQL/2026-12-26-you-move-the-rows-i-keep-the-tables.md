---
title: You Move the Rows, I Keep the Tables
date: '2026-12-26'
source: https://dev.to/mstdokumaci/you-move-the-rows-i-keep-the-tables-4a15
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-12-24-the-next-page-after-null]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
status: unread
---

> **TL;DR:** How schema migrations work in ZyncBase, and how your SQL stays inside the lines For many years I used Alembic with SQLAlchemy on Postgres. Preparing a migration and running it on production was always one of the most str…

## What’s new and why it matters
How schema migrations work in ZyncBase, and how your SQL stays inside the lines For many years I used Alembic with SQLAlchemy on Postgres. Preparing a migration and running it on production was always one of the most stressful parts of maintaining a live app. Bad code you can roll back. A dropped column is gone unless you have a copy somewhere, and putting it back is nobody's idea of a quiet afternoon. So when it came to ZyncBase, I wanted the developers who use it to have an easier time. ZyncBase is a self-hosted backend for web apps where several people work on the same records at once. It i…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mstdokumaci/you-move-the-rows-i-keep-the-tables-4a15

## Related notes
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-12-24-the-next-page-after-null]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]

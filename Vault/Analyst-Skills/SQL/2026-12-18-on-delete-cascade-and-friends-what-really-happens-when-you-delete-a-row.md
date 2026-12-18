---
title: 'ON DELETE CASCADE and friends: what really happens when you delete a row'
date: '2026-12-18'
source: https://medium.com/@arkdezin/on-delete-cascade-and-friends-what-really-happens-when-you-delete-a-row-5f8e40b292d7?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-08-25-postgresql-23001-error-causes-and-solutions-complete-guide]]'
- '[[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]'
- '[[2026-06-21-postgresql-23001-error-causes-and-solutions-complete-guide]]'
- '[[2026-09-13-from-10-to-10-million-rows-what-happens-to-postgresql-query-speed-and-disk-footprint-when-you-add]]'
- '[[2026-12-09-postgresql-interview-why-is-deleting-a-parent-row-slow-when-it-has-no-children]]'
- '[[2026-10-29-one-null-made-this-sql-query-return-zero-rows]]'
status: unread
---

> **TL;DR:** What happens to child rows when a parent is deleted: CASCADE, SET NULL, RESTRICT, NO ACTION and SET DEFAULT — through one schema… Continue reading on Medium »

## What’s new and why it matters
What happens to child rows when a parent is deleted: CASCADE, SET NULL, RESTRICT, NO ACTION and SET DEFAULT — through one schema… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@arkdezin/on-delete-cascade-and-friends-what-really-happens-when-you-delete-a-row-5f8e40b292d7?source=rss------sql-5

## Related notes
- [[2026-08-25-postgresql-23001-error-causes-and-solutions-complete-guide]]
- [[2026-10-01-on-delete-set-null-vs-cascade-vs-restrict-in-postgresql-which-to-use]]
- [[2026-06-21-postgresql-23001-error-causes-and-solutions-complete-guide]]
- [[2026-09-13-from-10-to-10-million-rows-what-happens-to-postgresql-query-speed-and-disk-footprint-when-you-add]]
- [[2026-12-09-postgresql-interview-why-is-deleting-a-parent-row-slow-when-it-has-no-children]]
- [[2026-10-29-one-null-made-this-sql-query-return-zero-rows]]

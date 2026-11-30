---
title: How Database Indexes Work, Explained on a Whiteboard
date: '2026-11-30'
source: https://dev.to/roshan_ican/how-database-indexes-work-explained-on-a-whiteboard-19gg
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#sql'
- '#tool'
related:
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-11-30-how-database-indexes-work-b-trees-explained]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-07-04-why-your-database-index-gets-ignored-and-how-to-design-one-that-isnt]]'
- '[[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]'
- '[[2026-10-03-database-indexes-explained-like-a-book-index]]'
status: unread
---

> **TL;DR:** Remember school notes? Remember taking notes in school? You had pages of math, science, English and social studies. To find one detail later, you had to flip through page after page. A book solves this with an index at t…

## What’s new and why it matters
Remember school notes? Remember taking notes in school? You had pages of math, science, English and social studies. To find one detail later, you had to flip through page after page. A book solves this with an index at the back. You look up the topic, see the page number, and go straight there. A database index is the same idea. Let's see why a database needs one. A database has the same job A database has the same job, just on a much bigger scale. Say your app shows a user's feed and asks for one person's recent posts: SELECT id , created_at , likes FROM posts WHERE user_id = 123 ORDER BY cre…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/roshan_ican/how-database-indexes-work-explained-on-a-whiteboard-19gg

## Related notes
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-11-30-how-database-indexes-work-b-trees-explained]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-07-04-why-your-database-index-gets-ignored-and-how-to-design-one-that-isnt]]
- [[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]
- [[2026-10-03-database-indexes-explained-like-a-book-index]]

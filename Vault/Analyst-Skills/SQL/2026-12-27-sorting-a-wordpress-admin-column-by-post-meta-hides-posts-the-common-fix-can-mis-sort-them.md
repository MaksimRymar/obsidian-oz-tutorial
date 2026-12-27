---
title: Sorting a WordPress admin column by post meta hides posts. The common fix can
  mis-sort them.
date: '2026-12-27'
source: https://dev.to/peterlongpro/sorting-a-wordpress-admin-column-by-post-meta-hides-posts-the-common-fix-can-mis-sort-them-28d0
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-12-22-why-sql-counts-one-task-when-your-project-has-none]]'
- '[[2026-10-17-why-did-ls-sort-clip10-before-clip1-three-orders-for-one-folder-of-numbered-clips]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** This article was generated with AI. The code was run on a local WordPress 6.9.1 site, and the row counts and SQL below come from those runs. You add a column to the Posts list, make it sortable by a meta value, click the…

## What’s new and why it matters
This article was generated with AI. The code was run on a local WordPress 6.9.1 site, and the row counts and SQL below come from those runs. You add a column to the Posts list, make it sortable by a meta value, click the header, and some posts disappear. No error. The posts without that meta key are gone. I tested this with a featured image column, where the missing posts are exactly the ones you were looking for. Setup Seven posts, three without a featured image. WordPress stores the image as _thumbnail_id in post meta, and a post without an image has no such row. add_filter ( 'manage_post_po…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/peterlongpro/sorting-a-wordpress-admin-column-by-post-meta-hides-posts-the-common-fix-can-mis-sort-them-28d0

## Related notes
- [[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-12-22-why-sql-counts-one-task-when-your-project-has-none]]
- [[2026-10-17-why-did-ls-sort-clip10-before-clip1-three-orders-for-one-folder-of-numbered-clips]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]

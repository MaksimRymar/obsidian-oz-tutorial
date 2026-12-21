---
title: 'Page 2 is where it breaks: paginating a feed built from overlapping queries'
date: '2026-12-20'
source: https://dev.to/konstantinos_chantzis/page-2-is-where-it-breaks-paginating-a-feed-built-from-overlapping-queries-2g4e
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#career'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]'
- '[[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]'
status: unread
---

> **TL;DR:** Keyset pagination handles one ordered query. Here's what I added when one page is filled by several queries that can return the same rows. I was building a feed. The first couple of rows on each page come from a priority…

## What’s new and why it matters
Keyset pagination handles one ordered query. Here's what I added when one page is filled by several queries that can return the same rows. I was building a feed. The first couple of rows on each page come from a priority query, and the rest of the page is filled from a broader query over all items. The two overlap: a priority item is also an "all items" item. Page 1 is easy. Page 2 is where it breaks. The problem in five rows Take items #48 to #52, sorted by (sort_key, id) descending. The priority category holds #51, #49 and #48, but the priority stage only gets two slots. A page holds three r…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/konstantinos_chantzis/page-2-is-where-it-breaks-paginating-a-feed-built-from-overlapping-queries-2g4e

## Related notes
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-12-12-postgresql-indexes-explained-with-explain-analyze]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]
- [[2026-11-13-postgres-not-using-your-index-its-counting-pages-not-rows]]

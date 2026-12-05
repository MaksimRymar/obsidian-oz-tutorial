---
title: Deleting a SQLite mirror table nothing had read in a year
date: '2026-12-05'
source: https://dev.to/puritanic/deleting-a-sqlite-mirror-table-nothing-had-read-in-a-year-5a4
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]'
- '[[2026-10-25-an-empty-column-is-not-an-external-caller]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
status: unread
---

> **TL;DR:** Most of us read INSERT OR REPLACE in SQLite as "upsert" (I did too, until recently), and this post is about what it does instead, and about a table in an iOS app I'm working on that was getting it wrong for a year withou…

## What’s new and why it matters
Most of us read INSERT OR REPLACE in SQLite as "upsert" (I did too, until recently), and this post is about what it does instead, and about a table in an iOS app I'm working on that was getting it wrong for a year without anybody noticing, mostly because nobody was looking at the table at all. TLDR: INSERT OR REPLACE deletes the conflicting row and inserts a new one. With foreign keys on, that delete fires ON DELETE CASCADE on every child table, and an FTS5 table gets a second row instead of an updated one. And before fixing a write path like that, check whether anything reads the table. Where…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/puritanic/deleting-a-sqlite-mirror-table-nothing-had-read-in-a-year-5a4

## Related notes
- [[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]
- [[2026-10-25-an-empty-column-is-not-an-external-caller]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]

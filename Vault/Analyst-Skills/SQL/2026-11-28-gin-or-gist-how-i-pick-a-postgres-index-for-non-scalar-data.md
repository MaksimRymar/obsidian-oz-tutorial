---
title: GIN or GiST? How I pick a Postgres index for non-scalar data
date: '2026-11-28'
source: https://dev.to/darshan_turakhia/gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data-162h
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-04-10-postgresql-gin-indexes-jsonb-arrays-full-text-search]]'
- '[[2026-09-07-bloom-filters-for-data-engineers-cheap-membership-tests]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
status: unread
---

> **TL;DR:** I used to reach for GIN on every Postgres column that wasn't a plain scalar, and for a long time that worked. Then I hit a table that took constant writes, and the GIN index became the slowest part of every insert. That'…

## What’s new and why it matters
I used to reach for GIN on every Postgres column that wasn't a plain scalar, and for a long time that worked. Then I hit a table that took constant writes, and the GIN index became the slowest part of every insert. That's when I went back and worked out what GIN and GiST each do, instead of treating them as two spellings of "the other index." What GIN stores GIN is an inverted index. Each value is split into keys, and each distinct key points at the list of rows containing it. An array {red, blue} adds two keys. A tsvector adds one per lexeme. A jsonb document adds its keys and values. A query…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/darshan_turakhia/gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data-162h

## Related notes
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-04-10-postgresql-gin-indexes-jsonb-arrays-full-text-search]]
- [[2026-09-07-bloom-filters-for-data-engineers-cheap-membership-tests]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]

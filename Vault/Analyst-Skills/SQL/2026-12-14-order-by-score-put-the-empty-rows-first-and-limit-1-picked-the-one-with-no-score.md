---
title: ORDER BY score put the empty rows first, and LIMIT 1 picked the one with no
  score
date: '2026-12-14'
source: https://dev.to/autocatsol/order-by-score-put-the-empty-rows-first-and-limit-1-picked-the-one-with-no-score-3dna
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
status: unread
---

> **TL;DR:** A daily mail listed the account with the lowest health score, and one morning it listed an account that had never reported a score at all. The query was SELECT ... ORDER BY score LIMIT 1 . The empty value was not zero an…

## What’s new and why it matters
A daily mail listed the account with the lowest health score, and one morning it listed an account that had never reported a score at all. The query was SELECT ... ORDER BY score LIMIT 1 . The empty value was not zero and not a bug in the report: in SQLite, ascending order puts NULLs first, so the row with no score was the smallest score the database could find. That is the default, not an accident, and it is not the same default in every database. I built a six-row table on SQLite 3.46.1 through Python and measured the placements, the type order in a mixed column and what an index does to all…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/autocatsol/order-by-score-put-the-empty-rows-first-and-limit-1-picked-the-one-with-no-score-3dna

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]

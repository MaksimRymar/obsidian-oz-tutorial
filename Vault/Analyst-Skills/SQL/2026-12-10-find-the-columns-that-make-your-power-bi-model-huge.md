---
title: Find the columns that make your Power BI model huge
date: '2026-12-10'
source: https://dev.to/oj1596/find-the-columns-that-make-your-power-bi-model-huge-3k7i
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tableau'
related:
- '[[2026-11-28-gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
status: unread
---

> **TL;DR:** A Power BI model that takes a long time to open, refresh or respond is often big for a simple reason: a few columns hold far more unique values than they need to. This article shows how to find those columns in your own…

## What’s new and why it matters
A Power BI model that takes a long time to open, refresh or respond is often big for a simple reason: a few columns hold far more unique values than they need to. This article shows how to find those columns in your own model and what to do about each one. Why uniqueness matters Power BI's engine (VertiPaq) stores each column on its own, in a compressed form. It builds a dictionary of the distinct values, then stores a short reference for every row. The fewer distinct values, the smaller the dictionary and the better the compression. A column such as Country has a few hundred values across mil…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/oj1596/find-the-columns-that-make-your-power-bi-model-huge-3k7i

## Related notes
- [[2026-11-28-gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]

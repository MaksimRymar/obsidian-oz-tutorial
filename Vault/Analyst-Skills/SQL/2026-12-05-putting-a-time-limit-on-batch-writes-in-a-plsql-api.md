---
title: Putting a time limit on batch writes in a PL/SQL API
date: '2026-12-05'
source: https://dev.to/puritanic/putting-a-time-limit-on-batch-writes-in-a-plsql-api-1715
domain: SQL
relevance: 🟡
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-09-30-a-select-that-returned-more-rows-than-its-limit]]'
status: unread
---

> **TL;DR:** This post is about giving a write request a time limit in an API that lives mostly in Oracle PL/SQL, where one request can create, update, upsert or delete a whole list of objects, and the layer in front of it wanted to…

## What’s new and why it matters
This post is about giving a write request a time limit in an API that lives mostly in Oracle PL/SQL, where one request can create, update, upsert or delete a whole list of objects, and the layer in front of it wanted to be able to say "you have this many seconds, then stop". For a read that's simple, you cancel the query and nothing changed, but for a write it isn't, because by the time the limit passes some objects are saved, one may be halfway through, and the rest never started, and the caller has to be able to tell which is which. Most of the work went into two questions, where the deadlin…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/puritanic/putting-a-time-limit-on-batch-writes-in-a-plsql-api-1715

## Related notes
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-09-30-a-select-that-returned-more-rows-than-its-limit]]

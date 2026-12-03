---
title: 'Crow''s foot notation: a visual cheat sheet'
date: '2026-12-03'
source: https://dev.to/arkdezin/crows-foot-notation-a-visual-cheat-sheet-hio
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-10-28-mysql-workbench-alternative-er-diagrams-past-250-tables]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-03-05-learning-sql-join-and-window-functions]]'
status: unread
---

> **TL;DR:** Every ER diagram ends up saying the same three things: which tables exist, which columns link them, and how many rows one row can relate to on the other side. Crow's foot notation is just the shorthand for that last part…

## What’s new and why it matters
Every ER diagram ends up saying the same three things: which tables exist, which columns link them, and how many rows one row can relate to on the other side. Crow's foot notation is just the shorthand for that last part — four little symbols that turn "a user has orders, plural, but maybe none yet" into a mark on a line. The four endings Every line end is one of these — nothing more to memorize: Ending Name Read as In SQL two ticks ‖ Exactly one must have one, only one FK NOT NULL + UNIQUE ring + tick o‖ Zero or one may have one, or none nullable FK + UNIQUE tick + foot ‖< One or many must ha…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/arkdezin/crows-foot-notation-a-visual-cheat-sheet-hio

## Related notes
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-10-28-mysql-workbench-alternative-er-diagrams-past-250-tables]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-03-05-learning-sql-join-and-window-functions]]

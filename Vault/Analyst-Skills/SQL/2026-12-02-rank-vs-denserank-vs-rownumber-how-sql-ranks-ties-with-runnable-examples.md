---
title: 'RANK vs DENSE_RANK vs ROW_NUMBER: how SQL ranks ties (with runnable examples)'
date: '2026-12-02'
source: https://dev.to/sahilta84047110/rank-vs-denserank-vs-rownumber-how-sql-ranks-ties-with-runnable-examples-2f0f
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-09-07-sql-for-beginners-window-functions-vs-group-by]]'
- '[[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]'
- '[[2026-11-18-sql-window-functions-explained-with-examples-you-can-run]]'
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
- '[[2026-07-01-10-sql-window-functions-that-separate-junior-from-senior-developers]]'
status: unread
---

> **TL;DR:** ROW_NUMBER() , RANK() and DENSE_RANK() are SQL window functions that number rows in the order you give them. They only differ when two rows tie: ROW_NUMBER() still gives each row its own number, RANK() gives tied rows th…

## What’s new and why it matters
ROW_NUMBER() , RANK() and DENSE_RANK() are SQL window functions that number rows in the order you give them. They only differ when two rows tie: ROW_NUMBER() still gives each row its own number, RANK() gives tied rows the same number and then skips ahead (1, 2, 2, 4), DENSE_RANK() gives them the same number and carries on without a gap (1, 2, 2, 3). The difference in one table Take five students with scores 95, 90, 90, 85 and 80, ordered from highest to lowest. Function Tied rows get Gap after a tie Scores 95, 90, 90, 85 Typical use ROW_NUMBER() Different numbers No 1, 2, 3, 4 One row per grou…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/sahilta84047110/rank-vs-denserank-vs-rownumber-how-sql-ranks-ties-with-runnable-examples-2f0f

## Related notes
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-09-07-sql-for-beginners-window-functions-vs-group-by]]
- [[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]
- [[2026-11-18-sql-window-functions-explained-with-examples-you-can-run]]
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]
- [[2026-07-01-10-sql-window-functions-that-separate-junior-from-senior-developers]]

---
title: A DELETE with no WHERE deletes every row — and it passes code review
date: '2026-11-30'
source: https://dev.to/vikram1318/a-delete-with-no-where-deletes-every-row-and-it-passes-code-review-bap
domain: SQL
relevance: 🔴
tags:
- '#best-practice'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]'
- '[[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]'
- '[[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]'
- '[[2026-11-29-your-power-bi-grand-total-is-lying-to-you]]'
- '[[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]'
- '[[2026-07-24-long-running-sql-queries-a-sample-exploration]]'
status: unread
---

> **TL;DR:** A DELETE with no WHERE deletes every row — and it passes code review The most dangerous line in most codebases is not exotic. It is DELETE FROM products; — a cleanup script that looks harmless, passes review, and wipes a…

## What’s new and why it matters
A DELETE with no WHERE deletes every row — and it passes code review The most dangerous line in most codebases is not exotic. It is DELETE FROM products; — a cleanup script that looks harmless, passes review, and wipes a table the day it runs against the wrong database. The same goes for SELECT * FROM orders CROSS JOIN customers; , which pairs every row with every row before anyone notices the report has 300 billion rows. I built a free skill that catches these before production does: SQL Query Smell Detector. TL;DR Hand it a JSON file of queries (or a plain .sql file). A stdlib-only Python sc…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/vikram1318/a-delete-with-no-where-deletes-every-row-and-it-passes-code-review-bap

## Related notes
- [[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]
- [[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]
- [[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]
- [[2026-11-29-your-power-bi-grand-total-is-lying-to-you]]
- [[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]
- [[2026-07-24-long-running-sql-queries-a-sample-exploration]]

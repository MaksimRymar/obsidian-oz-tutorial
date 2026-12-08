---
title: I Made SQL Play Snake. PostgreSQL, SQL Server and Oracle Each Fought Back Differently
date: '2026-12-07'
source: https://dev.to/the_dba/i-made-sql-play-snake-postgresql-sql-server-and-oracle-each-fought-back-differently-2l82
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-07-one-sql-query-digs-a-maze-and-solves-it-and-why-oracle-saw-a-cycle-that-isnt-there]]'
- '[[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]'
- '[[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
status: unread
---

> **TL;DR:** Hey folks. This one is just for fun. I wanted to see if a single SQL query could play Snake by itself: pick every move, place every apple, and stop when the snake traps itself. Then I wanted the exact same game in Postgr…

## What’s new and why it matters
Hey folks. This one is just for fun. I wanted to see if a single SQL query could play Snake by itself: pick every move, place every apple, and stop when the snake traps itself. Then I wanted the exact same game in PostgreSQL, SQL Server and Oracle. The game part worked. The interesting part was that each database refused my query in its own way. All the code is on GitHub: playground/sql-art-for-fun/snake . It's part of a new corner of the blog, SQL Art for Fun . The setup Everything ran in Docker on my 16 GB Windows laptop: PostgreSQL 17.12 SQL Server 2022 Oracle AI Database 26ai Free (23.26.3…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/the_dba/i-made-sql-play-snake-postgresql-sql-server-and-oracle-each-fought-back-differently-2l82

## Related notes
- [[2026-12-07-one-sql-query-digs-a-maze-and-solves-it-and-why-oracle-saw-a-cycle-that-isnt-there]]
- [[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]
- [[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]

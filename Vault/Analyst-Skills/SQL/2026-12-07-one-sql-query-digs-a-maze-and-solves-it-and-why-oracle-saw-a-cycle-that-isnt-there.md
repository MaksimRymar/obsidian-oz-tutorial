---
title: One SQL Query Digs a Maze and Solves It. And Why Oracle Saw a Cycle That Isn't
  There
date: '2026-12-07'
source: https://dev.to/the_dba/one-sql-query-digs-a-maze-and-solves-it-and-why-oracle-saw-a-cycle-that-isnt-there-pmf
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]'
- '[[2026-09-24-sql-database-projects-and-ai-a-match-made-in-heaven]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
status: unread
---

> **TL;DR:** Hi DBAs. After the Snake , I wanted something with a clear end: a maze. One SQL query digs it, and the same query walks through it and finds the way out. Then the usual extra round: the exact same maze in PostgreSQL, SQL…

## What’s new and why it matters
Hi DBAs. After the Snake , I wanted something with a clear end: a maze. One SQL query digs it, and the same query walks through it and finds the way out. Then the usual extra round: the exact same maze in PostgreSQL, SQL Server and Oracle. And this time I finally found out why Oracle kept telling me about a cycle that doesn't exist. I asked about it at the end of the Snake post. Now I have the answer. The code is on GitHub: playground/sql-art-for-fun/maze . It belongs to the SQL Art for Fun corner of the blog. The setup Same lab as before, Docker on my 16 GB Windows laptop: PostgreSQL 17 SQL S…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/the_dba/one-sql-query-digs-a-maze-and-solves-it-and-why-oracle-saw-a-cycle-that-isnt-there-pmf

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]
- [[2026-09-24-sql-database-projects-and-ai-a-match-made-in-heaven]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]

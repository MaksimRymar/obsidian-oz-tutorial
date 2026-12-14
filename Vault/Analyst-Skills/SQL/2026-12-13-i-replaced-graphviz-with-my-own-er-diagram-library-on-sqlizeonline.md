---
title: I replaced Graphviz with my own ER diagram library on sqlize.online
date: '2026-12-13'
source: https://dev.to/rozhnev/i-replaced-graphviz-with-my-own-er-diagram-library-on-sqlizeonline-p56
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]'
- '[[2026-12-05-dont-trust-the-ais-sql-run-it-an-assistant-that-tests-its-own-answers-on-a-real-database]]'
- '[[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]'
- '[[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]'
- '[[2026-11-10-oracle-developer-tools-one-workspace-for-sql-diagrams-and-charts]]'
- '[[2026-10-28-mysql-workbench-alternative-er-diagrams-past-250-tables]]'
status: unread
---

> **TL;DR:** sqlize.online is an online SQL sandbox: pick a database (MySQL, MariaDB, PostgreSQL, SQL Server, Oracle, SQLite, DuckDB, ClickHouse and more), write a query, run it, share a link. Next to the Run button there is an ER di…

## What’s new and why it matters
sqlize.online is an online SQL sandbox: pick a database (MySQL, MariaDB, PostgreSQL, SQL Server, Oracle, SQLite, DuckDB, ClickHouse and more), write a query, run it, share a link. Next to the Run button there is an ER diagram button: it reads the tables and foreign keys of the current database and draws them. For years that button was powered by viz.js 1.8.2, Graphviz compiled to JavaScript. It worked, but nobody liked the result, me included. So I wrote a small library for it, sqlize-erd , and today it is live on sqlize.online. Before This is the classic MySQL Sakila sample database, as the o…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/rozhnev/i-replaced-graphviz-with-my-own-er-diagram-library-on-sqlizeonline-p56

## Related notes
- [[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]
- [[2026-12-05-dont-trust-the-ais-sql-run-it-an-assistant-that-tests-its-own-answers-on-a-real-database]]
- [[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]
- [[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]
- [[2026-11-10-oracle-developer-tools-one-workspace-for-sql-diagrams-and-charts]]
- [[2026-10-28-mysql-workbench-alternative-er-diagrams-past-250-tables]]

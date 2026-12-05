---
title: 'Don''t trust the AI''s SQL, run it: an assistant that tests its own answers
  on a real database'
date: '2026-12-05'
source: https://dev.to/rozhnev/dont-trust-the-ais-sql-run-it-an-assistant-that-tests-its-own-answers-on-a-real-database-n88
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-03-30-i-stopped-pasting-ddl-into-random-chatbots-heres-the-local-windows-db-client-i-use]]'
- '[[2026-11-27-let-your-ai-assistant-run-sql-on-36-real-database-engines-the-sqlizeonline-mcp-server]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
status: unread
---

> **TL;DR:** Here's a pattern every SQL developer knows: a query fails, you paste the error into a chatbot, and it comes back with a confident fix. Is the fix right? The model doesn't know. It has never seen your database engine run…

## What’s new and why it matters
Here's a pattern every SQL developer knows: a query fails, you paste the error into a chatbot, and it comes back with a confident fix. Is the fix right? The model doesn't know. It has never seen your database engine run anything. You find out only after copying the query back and pressing Run. I run sqlize.online , an online SQL sandbox with 36 real database servers: MySQL, MariaDB, PostgreSQL, SQL Server, Oracle, SQLite, Firebird, DuckDB, ClickHouse and more. Since the servers are already there, the AI assistant I've just added does the obvious thing a chat window can't: it runs its own answe…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/rozhnev/dont-trust-the-ais-sql-run-it-an-assistant-that-tests-its-own-answers-on-a-real-database-n88

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-03-30-i-stopped-pasting-ddl-into-random-chatbots-heres-the-local-windows-db-client-i-use]]
- [[2026-11-27-let-your-ai-assistant-run-sql-on-36-real-database-engines-the-sqlizeonline-mcp-server]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]

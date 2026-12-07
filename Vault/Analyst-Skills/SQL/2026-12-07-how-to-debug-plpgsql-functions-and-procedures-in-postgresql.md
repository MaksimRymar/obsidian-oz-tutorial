---
title: How to Debug PL/pgSQL Functions and Procedures in PostgreSQL
date: '2026-12-07'
source: https://dev.to/databaseinsights/how-to-debug-plpgsql-functions-and-procedures-in-postgresql-4a90
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]'
- '[[2026-05-01-i-built-a-vs-code-extension-to-debug-mysql-queries-step-by-step]]'
- '[[2026-11-17-debugging-sql-should-be-just-like-debugging-code]]'
- '[[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]'
- '[[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]'
- '[[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]'
status: unread
---

> **TL;DR:** A breakpoint-driven alternative to RAISE NOTICE for PostgreSQL developers Debugging PL/pgSQL functions and procedures in PostgreSQL usually starts the same way. You add a RAISE NOTICE, run the call, read the output, move…

## What’s new and why it matters
A breakpoint-driven alternative to RAISE NOTICE for PostgreSQL developers Debugging PL/pgSQL functions and procedures in PostgreSQL usually starts the same way. You add a RAISE NOTICE, run the call, read the output, move the notice and run it again. It works, but it is slow, and it only shows you what you thought to log. This guide explains why PostgreSQL server-side code is hard to debug, lays out a breakpoint-driven workflow that replaces most of the guesswork and shows how to apply it with the PostgreSQL Debugger in dbForge Studio for PostgreSQL, one of several PostgreSQL development update…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/databaseinsights/how-to-debug-plpgsql-functions-and-procedures-in-postgresql-4a90

## Related notes
- [[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]
- [[2026-05-01-i-built-a-vs-code-extension-to-debug-mysql-queries-step-by-step]]
- [[2026-11-17-debugging-sql-should-be-just-like-debugging-code]]
- [[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]
- [[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]
- [[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]

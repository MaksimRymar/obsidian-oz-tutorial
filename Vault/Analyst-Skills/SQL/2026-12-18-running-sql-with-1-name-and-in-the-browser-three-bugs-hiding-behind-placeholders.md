---
title: 'Running SQL with $1, :name and ? in the browser: three bugs hiding behind
  placeholders'
date: '2026-12-18'
source: https://dev.to/devtoolkits_app/running-sql-with-1-name-and-in-the-browser-three-bugs-hiding-behind-placeholders-352g
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#library'
- '#sql'
- '#tool'
related:
- '[[2026-09-30-a-select-that-returned-more-rows-than-its-limit]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]'
- '[[2026-11-11-python-just-got-a-new-kind-of-string-it-could-end-a-whole-class-of-security-bugs]]'
- '[[2026-11-06-generic-sql-formatters-dont-know-postgresql-and-it-shows-tags-postgres-sql-tooling-webdev]]'
status: unread
---

> **TL;DR:** Copy a slow query out of a log and it looks like this: SELECT name , age FROM users WHERE id = $1 AND status = : status AND age > ? You can't run it, and you can't EXPLAIN it, until every placeholder has a value. I added…

## What’s new and why it matters
Copy a slow query out of a log and it looks like this: SELECT name , age FROM users WHERE id = $1 AND status = : status AND age > ? You can't run it, and you can't EXPLAIN it, until every placeholder has a value. I added that to a browser-only SQL tool (a SQL formatter and a query runner that executes in SQLite compiled to WebAssembly; nothing you paste leaves the page). It looked like a ten-minute job. It turned up three bugs. Bug 1: what counts as a placeholder The four common spellings are $1 (PostgreSQL), :name , @name (SQL Server) and ? (MySQL, JDBC). A regex finds them in one line. The r…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/devtoolkits_app/running-sql-with-1-name-and-in-the-browser-three-bugs-hiding-behind-placeholders-352g

## Related notes
- [[2026-09-30-a-select-that-returned-more-rows-than-its-limit]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]
- [[2026-11-11-python-just-got-a-new-kind-of-string-it-could-end-a-whole-class-of-security-bugs]]
- [[2026-11-06-generic-sql-formatters-dont-know-postgresql-and-it-shows-tags-postgres-sql-tooling-webdev]]

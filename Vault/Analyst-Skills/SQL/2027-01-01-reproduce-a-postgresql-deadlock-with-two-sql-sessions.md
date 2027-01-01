---
title: Reproduce a PostgreSQL Deadlock with Two SQL Sessions
date: '2027-01-01'
source: https://dev.to/qavilocareer/reproduce-a-postgresql-deadlock-with-two-sql-sessions-1adk
domain: SQL
relevance: 🔴
tags:
- '#career'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-07-03-postgresql-40p01-error-causes-and-solutions-complete-guide]]'
- '[[2026-09-06-postgresql-40p01-error-causes-and-solutions-complete-guide]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-10-31-how-to-fix-sql-server-deadlocks-causes-detection-and-real-fixes]]'
- '[[2026-12-25-currentsettinguuid-fails-only-after-set-local-the-setting-comes-back-as-an-empty-string-not-null]]'
- '[[2026-12-22-why-sql-counts-one-task-when-your-project-has-none]]'
status: unread
---

> **TL;DR:** Set up the two-row example In a scratch database, create the table once and commit the setup: CREATE TABLE lock_demo ( id integer PRIMARY KEY , quantity integer NOT NULL ) ; INSERT INTO lock_demo VALUES ( 101 , 20 ) , (…

## What’s new and why it matters
Set up the two-row example In a scratch database, create the table once and commit the setup: CREATE TABLE lock_demo ( id integer PRIMARY KEY , quantity integer NOT NULL ) ; INSERT INTO lock_demo VALUES ( 101 , 20 ) , ( 202 , 20 ) ; Open two independent psql sessions connected to the same scratch database. Use separate commands as shown below; don't paste both sessions into one terminal. Start in session A: BEGIN ; UPDATE lock_demo SET quantity = quantity - 1 WHERE id = 101 ; Now switch to session B: BEGIN ; UPDATE lock_demo SET quantity = quantity - 1 WHERE id = 202 ; Back in A, run: UPDATE l…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/qavilocareer/reproduce-a-postgresql-deadlock-with-two-sql-sessions-1adk

## Related notes
- [[2026-07-03-postgresql-40p01-error-causes-and-solutions-complete-guide]]
- [[2026-09-06-postgresql-40p01-error-causes-and-solutions-complete-guide]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-10-31-how-to-fix-sql-server-deadlocks-causes-detection-and-real-fixes]]
- [[2026-12-25-currentsettinguuid-fails-only-after-set-local-the-setting-comes-back-as-an-empty-string-not-null]]
- [[2026-12-22-why-sql-counts-one-task-when-your-project-has-none]]

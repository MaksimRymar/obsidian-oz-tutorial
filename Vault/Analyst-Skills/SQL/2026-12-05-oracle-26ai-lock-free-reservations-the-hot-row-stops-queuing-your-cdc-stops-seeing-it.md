---
title: 'Oracle 26ai Lock-Free Reservations: The Hot Row Stops Queuing. Your CDC Stops
  Seeing It.'
date: '2026-12-05'
source: https://dev.to/uptimearchitect/oracle-26ai-lock-free-reservations-the-hot-row-stops-queuing-your-cdc-stops-seeing-it-eji
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-09-08-postgres-autovacuum-isnt-keeping-up-diagnosing-bloat-long-transactions-and-wraparound-warnings]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
status: unread
---

> **TL;DR:** Every system has a hot row. The stock count of the product on sale, the seat counter of a popular flight, the balance of the account everything is paid from. Each sale does qty = qty - 1 , and each one takes the row lock…

## What’s new and why it matters
Every system has a hot row. The stock count of the product on sale, the seat counter of a popular flight, the balance of the account everything is paid from. Each sale does qty = qty - 1 , and each one takes the row lock and holds it until commit. Under load, the sessions line up behind each other in enq: TX - row lock contention , and the time a transaction spends between its update and its commit becomes the time everyone else waits. Oracle 23ai added a fix for exactly this, and 26ai keeps it: lock-free reservations . Mark the column RESERVABLE , and an update of it no longer locks the row.…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/uptimearchitect/oracle-26ai-lock-free-reservations-the-hot-row-stops-queuing-your-cdc-stops-seeing-it-eji

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-17-ora-00054-resource-busy-find-the-session-and-know-which-ddl-will-wait]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-09-08-postgres-autovacuum-isnt-keeping-up-diagnosing-bloat-long-transactions-and-wraparound-warnings]]
- [[2026-09-16-sql-joins-with-examples-of-each]]

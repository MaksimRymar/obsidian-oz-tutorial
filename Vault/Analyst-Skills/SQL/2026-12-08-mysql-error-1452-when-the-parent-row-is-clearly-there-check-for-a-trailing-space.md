---
title: MySQL ERROR 1452 when the parent row is clearly there? Check for a trailing
  space
date: '2026-12-08'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space-1fko
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
- '[[2026-08-16-oracle-ora-02291-error-causes-and-solutions-complete-guide]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-07-postgresql-23505-duplicate-key-right-after-a-data-migration-your-serial-sequence-is-behind]]'
status: unread
---

> **TL;DR:** You copy rows from an import table into the real table, and MySQL says Cannot add or update a child row: a foreign key constraint fails . You look at the data: the country code is JP , and JP is right there in the parent…

## What’s new and why it matters
You copy rows from an import table into the real table, and MySQL says Cannot add or update a child row: a foreign key constraint fails . You look at the data: the country code is JP , and JP is right there in the parent table. One cause that is easy to miss: the imported value is actually 'JP ' with a trailing space . I reproduced it on MySQL 8.4. All output below is real mysql client output. Setup: parent table, child table with a foreign key, and an import table CREATE TABLE countries ( code VARCHAR ( 5 ) PRIMARY KEY , name VARCHAR ( 50 ) ) ; CREATE TABLE customers ( id INT PRIMARY KEY , na…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space-1fko

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
- [[2026-08-16-oracle-ora-02291-error-causes-and-solutions-complete-guide]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-07-postgresql-23505-duplicate-key-right-after-a-data-migration-your-serial-sequence-is-behind]]

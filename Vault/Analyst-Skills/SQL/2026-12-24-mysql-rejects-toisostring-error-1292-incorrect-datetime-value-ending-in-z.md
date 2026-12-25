---
title: 'MySQL rejects toISOString(): ERROR 1292 Incorrect datetime value ending in
  Z'
date: '2026-12-24'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-rejects-toisostring-error-1292-incorrect-datetime-value-ending-in-z-5dbi
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
- '[[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-08-sqlite-error-no-such-column-usually-missing-quotes-plus-4-other-causes]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-12-21-postgresql-function-rounddouble-precision-integer-does-not-exist]]'
status: unread
---

> **TL;DR:** The front end sends new Date().toISOString() , the API passes it straight to an INSERT, and MySQL answers with ERROR 1292 (22007): Incorrect datetime value . The date is valid. The problem is the single letter Z at the e…

## What’s new and why it matters
The front end sends new Date().toISOString() , the API passes it straight to an INSERT, and MySQL answers with ERROR 1292 (22007): Incorrect datetime value . The date is valid. The problem is the single letter Z at the end. Reproduced on MySQL 8.4.13. Every output below is real mysql client output. Setup CREATE TABLE events ( id INT PRIMARY KEY , happened_at DATETIME ) ; Reproduce INSERT INTO events VALUES ( 1 , '2026-11-30T10:00:00.000Z' ) ; ERROR 1292 (22007): Incorrect datetime value: '2026-11-30T10:00:00.000Z' for column 'happened_at' at row 1 The message quotes the whole value, so it is e…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-rejects-toisostring-error-1292-incorrect-datetime-value-ending-in-z-5dbi

## Related notes
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]
- [[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-08-sqlite-error-no-such-column-usually-missing-quotes-plus-4-other-causes]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-12-21-postgresql-function-rounddouble-precision-integer-does-not-exist]]

---
title: 'PostgreSQL: function round(double precision, integer) does not exist'
date: '2026-12-21'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/postgresql-function-rounddouble-precision-integer-does-not-exist-7dm
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
- '[[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-12-12-ora-01722-even-after-trim-check-for-a-non-breaking-space-u00a0]]'
status: unread
---

> **TL;DR:** You write round(val, 2) the way you would in Oracle or MySQL, and PostgreSQL answers with ERROR: 42883: function round(double precision, integer) does not exist . The function name is right, so why "does not exist"? Beca…

## What’s new and why it matters
You write round(val, 2) the way you would in Oracle or MySQL, and PostgreSQL answers with ERROR: 42883: function round(double precision, integer) does not exist . The function name is right, so why "does not exist"? Because the two-argument round(…, integer) only exists for numeric . Reproduced on PostgreSQL 17. Every output below is real psql output. Setup CREATE TABLE measurements ( id int PRIMARY KEY , val double precision ) ; INSERT INTO measurements VALUES ( 1 , 3.14159 ) , ( 2 , 2.71828 ) ; Reproduce SELECT id , round ( val , 2 ) FROM measurements ; ERROR : 42883 : function round ( doubl…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/postgresql-function-rounddouble-precision-integer-does-not-exist-7dm

## Related notes
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]
- [[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-12-12-ora-01722-even-after-trim-check-for-a-non-breaking-space-u00a0]]

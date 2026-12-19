---
title: 'MySQL ERROR 1364 Field ''id'' doesn''t have a default value: the primary key
  has no AUTO_INCREMENT'
date: '2026-12-18'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement-f8h
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
status: unread
---

> **TL;DR:** You run INSERT INTO members (name) VALUES ('Lee'); and get ERROR 1364 (HY000): Field 'id' doesn't have a default value . The id is the primary key, so surely MySQL numbers it for you? Not unless the column says so. This…

## What’s new and why it matters
You run INSERT INTO members (name) VALUES ('Lee'); and get ERROR 1364 (HY000): Field 'id' doesn't have a default value . The id is the primary key, so surely MySQL numbers it for you? Not unless the column says so. This shows up a lot with tables migrated from another database or rewritten by hand. I reproduced it on MySQL 8.4. All output below is real mysql client output. Setup A table with a primary key but no AUTO_INCREMENT: CREATE TABLE members ( id INT NOT NULL PRIMARY KEY , name VARCHAR ( 30 ) ) ; INSERT INTO members VALUES ( 1 , 'Kim' ) ; Query OK, 0 rows affected ( 0.01 sec ) Query OK,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement-f8h

## Related notes
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]

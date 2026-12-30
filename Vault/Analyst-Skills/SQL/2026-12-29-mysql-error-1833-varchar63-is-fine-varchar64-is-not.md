---
title: 'MySQL ERROR 1833: VARCHAR(63) is fine, VARCHAR(64) is not'
date: '2026-12-29'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1833-varchar63-is-fine-varchar64-is-not-57
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
related:
- '[[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-12-28-error-1506-keep-the-foreign-key-and-partition-only-the-history-table]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** I was widening a VARCHAR(20) column that a foreign key references. Going to 63 worked without a word. Going to 64 gave me ERROR 1833 . Here is what that one character changes. Everything below was run on MySQL 8.4.13, an…

## What’s new and why it matters
I was widening a VARCHAR(20) column that a foreign key references. Going to 63 worked without a word. Going to 64 gave me ERROR 1833 . Here is what that one character changes. Everything below was run on MySQL 8.4.13, and the output is real. Setup CREATE TABLE products ( sku VARCHAR ( 20 ) NOT NULL PRIMARY KEY , name VARCHAR ( 30 ) ) ; CREATE TABLE stock ( id INT NOT NULL PRIMARY KEY , sku VARCHAR ( 20 ) , qty INT , CONSTRAINT fk_stock_sku FOREIGN KEY ( sku ) REFERENCES products ( sku ) ) ; INSERT INTO products VALUES ( 'A-100' , 'Desk' ) ; INSERT INTO stock VALUES ( 1 , 'A-100' , 5 ) ; ALTER…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1833-varchar63-is-fine-varchar64-is-not-57

## Related notes
- [[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-12-28-error-1506-keep-the-foreign-key-and-partition-only-the-history-table]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]

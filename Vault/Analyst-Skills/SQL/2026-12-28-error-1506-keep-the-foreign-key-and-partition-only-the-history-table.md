---
title: 'ERROR 1506: keep the foreign key and partition only the history table'
date: '2026-12-28'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/error-1506-keep-the-foreign-key-and-partition-only-the-history-table-4g5b
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]'
status: unread
---

> **TL;DR:** I wanted to drop old orders by year, so I tried to partition orders . MySQL refused, because the table has a foreign key. The usual advice is to give up one of the two. For cleaning up old data there is a third way: leav…

## What’s new and why it matters
I wanted to drop old orders by year, so I tried to partition orders . MySQL refused, because the table has a foreign key. The usual advice is to give up one of the two. For cleaning up old data there is a third way: leave orders alone and partition a history table. Everything below was run on MySQL 8.4.13, and the output is real. Setup CREATE TABLE customers ( id INT PRIMARY KEY , name VARCHAR ( 20 ) ) ; CREATE TABLE orders ( id INT , order_date DATE , customer_id INT , PRIMARY KEY ( id , order_date ) , CONSTRAINT orders_customer_fk FOREIGN KEY ( customer_id ) REFERENCES customers ( id ) ) ; I…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/error-1506-keep-the-foreign-key-and-partition-only-the-history-table-4g5b

## Related notes
- [[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-09-29-the-not-in-trap-why-your-sql-query-returns-zero-rows]]

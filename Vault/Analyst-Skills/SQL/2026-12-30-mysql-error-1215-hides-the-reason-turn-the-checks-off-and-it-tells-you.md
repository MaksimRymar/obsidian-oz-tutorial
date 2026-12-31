---
title: MySQL ERROR 1215 hides the reason. Turn the checks off and it tells you
date: '2026-12-30'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1215-hides-the-reason-turn-the-checks-off-and-it-tells-you-1hn2
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]'
- '[[2026-12-29-mysql-error-1833-varchar63-is-fine-varchar64-is-not]]'
- '[[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-12-28-error-1506-keep-the-foreign-key-and-partition-only-the-history-table]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** A CREATE TABLE with no foreign key in it failed with Cannot add foreign key constraint . The message names no constraint and no column. Then I ran the same statement with FOREIGN_KEY_CHECKS = 0 . It failed again, but thi…

## What’s new and why it matters
A CREATE TABLE with no foreign key in it failed with Cannot add foreign key constraint . The message names no constraint and no column. Then I ran the same statement with FOREIGN_KEY_CHECKS = 0 . It failed again, but this time with an error that explained the problem. Everything below was run on MySQL 8.4.13, and the output is real. Setup: the child comes first SET FOREIGN_KEY_CHECKS = 0 ; CREATE TABLE orders ( id INT AUTO_INCREMENT PRIMARY KEY , user_id INT , CONSTRAINT fk_orders_user FOREIGN KEY ( user_id ) REFERENCES users ( id ) ) ; SET FOREIGN_KEY_CHECKS = 1 ; Migrations and dump imports…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/mysql-error-1215-hides-the-reason-turn-the-checks-off-and-it-tells-you-1hn2

## Related notes
- [[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]
- [[2026-12-29-mysql-error-1833-varchar63-is-fine-varchar64-is-not]]
- [[2026-12-08-mysql-error-1452-when-the-parent-row-is-clearly-there-check-for-a-trailing-space]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-12-28-error-1506-keep-the-foreign-key-and-partition-only-the-history-table]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]

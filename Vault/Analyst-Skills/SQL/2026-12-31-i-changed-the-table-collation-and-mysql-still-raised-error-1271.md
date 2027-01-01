---
title: I changed the table collation and MySQL still raised ERROR 1271
date: '2026-12-31'
source: https://dev.to/mer_go_2e02357bc2e0ccdaf3/i-changed-the-table-collation-and-mysql-still-raised-error-1271-58na
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-11-18-mysql-utf8mb3-to-utf8mb4-what-convert-to-character-set-locks-refuses-and-silently-changes]]'
- '[[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
status: unread
---

> **TL;DR:** UNION failed with Illegal mix of collations , so I changed the collation of the older table. The next run failed with the same error. The ALTER TABLE had worked. It just does not touch the columns that already exist. Eve…

## What’s new and why it matters
UNION failed with Illegal mix of collations , so I changed the collation of the older table. The next run failed with the same error. The ALTER TABLE had worked. It just does not touch the columns that already exist. Everything below was run on MySQL 8.4.13, and the output is real. Setup CREATE TABLE customers ( name VARCHAR ( 20 ) ) COLLATE utf8mb4_0900_ai_ci ; CREATE TABLE old_customers ( name VARCHAR ( 20 ) ) COLLATE utf8mb4_general_ci ; INSERT INTO customers VALUES ( 'Kim' ) , ( 'Lee' ) ; INSERT INTO old_customers VALUES ( 'Park' ) , ( 'Kim' ) ; ALTER TABLE old_customers COLLATE utf8mb4_09…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mer_go_2e02357bc2e0ccdaf3/i-changed-the-table-collation-and-mysql-still-raised-error-1271-58na

## Related notes
- [[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-11-18-mysql-utf8mb3-to-utf8mb4-what-convert-to-character-set-locks-refuses-and-silently-changes]]
- [[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]

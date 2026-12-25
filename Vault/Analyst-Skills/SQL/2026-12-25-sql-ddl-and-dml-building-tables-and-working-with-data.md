---
title: 'SQL DDL and DML: Building Tables and Working With Data'
date: '2026-12-25'
source: https://dev.to/atuti_/sql-ddl-and-dml-building-tables-and-working-with-data-4k9f
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-09-14-ddl-and-dml-what-are-they]]'
- '[[2026-04-12-unpacking-the-language-of-data-ddl-dml-filtering-and-transformation]]'
- '[[2026-09-10-ddl-dml-the-two-halves-of-sql]]'
- '[[2026-04-12-sql-article]]'
- '[[2026-12-22-sql-delete-vs-truncate-vs-drop-do-you-know-the-difference]]'
- '[[2026-05-23-create-table-alter-table-in-sql-schema-design-for-data-engineers]]'
status: unread
---

> **TL;DR:** SQL commands do different jobs. Some shape the database itself, and others work with the rows inside it. Knowing which is which helps you avoid expensive mistakes. What is DDL? Data Definition Language (DDL) defines stru…

## What’s new and why it matters
SQL commands do different jobs. Some shape the database itself, and others work with the rows inside it. Knowing which is which helps you avoid expensive mistakes. What is DDL? Data Definition Language (DDL) defines structure: tables, columns, data types and constraints. Command What it does CREATE Makes a new object, such as a table ALTER Changes an existing object TRUNCATE Removes all rows but keeps the table DROP Removes the table and its data What is DML? Data Manipulation Language (DML) works with the data inside those tables. Command What it does INSERT Adds rows UPDATE Changes rows DELE…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/atuti_/sql-ddl-and-dml-building-tables-and-working-with-data-4k9f

## Related notes
- [[2026-09-14-ddl-and-dml-what-are-they]]
- [[2026-04-12-unpacking-the-language-of-data-ddl-dml-filtering-and-transformation]]
- [[2026-09-10-ddl-dml-the-two-halves-of-sql]]
- [[2026-04-12-sql-article]]
- [[2026-12-22-sql-delete-vs-truncate-vs-drop-do-you-know-the-difference]]
- [[2026-05-23-create-table-alter-table-in-sql-schema-design-for-data-engineers]]

---
title: 'MySQL DATETIME vs TIMESTAMP: Which to Use, and What Converting a Column Does
  to Its Values'
date: '2026-11-30'
source: https://dev.to/tbson87/mysql-datetime-vs-timestamp-which-to-use-and-what-converting-a-column-does-to-its-values-41bd
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-11-24-sql-server-datetime-vs-datetime2-which-to-use-and-what-converting-an-existing-column-costs]]'
- '[[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]'
- '[[2026-11-18-mysql-utf8mb3-to-utf8mb4-what-convert-to-character-set-locks-refuses-and-silently-changes]]'
- '[[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]'
- '[[2026-10-21-sql-server-int-to-bigint-primary-key-four-ways-to-change-it-and-what-each-one-costs]]'
status: unread
---

> **TL;DR:** Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: Use DATETIME for MySQL timestamps and have the application write UTC: it holds years 1000 to 9999 and st…

## What’s new and why it matters
Disclosure: I build Schemity , a desktop ERD tool - this post is from our blog and uses it for the examples. TL;DR: Use DATETIME for MySQL timestamps and have the application write UTC: it holds years 1000 to 9999 and stores exactly what it is given. TIMESTAMP converts through the session time zone and refuses anything after 2038-01-19 03:14:07 UTC, which already rules it out for expiry dates and contracts. Converting a column between the two rewrites the table, and in either direction the session time zone decides what the values become. A MySQL TIMESTAMP column cannot hold a date after Janua…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tbson87/mysql-datetime-vs-timestamp-which-to-use-and-what-converting-a-column-does-to-its-values-41bd

## Related notes
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-11-24-sql-server-datetime-vs-datetime2-which-to-use-and-what-converting-an-existing-column-costs]]
- [[2026-09-26-postgresql-unique-constraint-vs-unique-index-which-to-use-and-how-to-add-one-without-locking-the-table]]
- [[2026-11-18-mysql-utf8mb3-to-utf8mb4-what-convert-to-character-set-locks-refuses-and-silently-changes]]
- [[2026-11-03-mysql-alter-table-which-changes-lock-the-table-and-how-to-make-one-fail-instead-of-copying]]
- [[2026-10-21-sql-server-int-to-bigint-primary-key-four-ways-to-change-it-and-what-each-one-costs]]

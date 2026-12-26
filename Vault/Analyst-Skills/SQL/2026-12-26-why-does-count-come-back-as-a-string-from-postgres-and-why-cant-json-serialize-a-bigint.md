---
title: Why does count(*) come back as a string from Postgres, and why can't JSON serialize
  a BigInt?
date: '2026-12-26'
source: https://dev.to/omqkhafi/why-does-count-come-back-as-a-string-from-postgres-and-why-cant-json-serialize-a-bigint-1n37
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#library'
- '#sql'
- '#tool'
related:
- '[[2026-10-08-your-postgres-id-columns-will-run-out-of-numbers-heres-a-10-second-check-and-the-trap-that-hides-it]]'
- '[[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]'
status: unread
---

> **TL;DR:** Short answer. count(*) returns bigint , a 64-bit integer. A JavaScript number holds integers exactly only up to 2^53 - 1, so postgres.js and node-postgres hand you bigint as a string such as "3" . If you switch the drive…

## What’s new and why it matters
Short answer. count(*) returns bigint , a 64-bit integer. A JavaScript number holds integers exactly only up to 2^53 - 1, so postgres.js and node-postgres hand you bigint as a string such as "3" . If you switch the driver to JavaScript BigInt , the numbers are exact, but JSON.stringify throws on them. The fixes are to cast in SQL ( count(*)::int ), to convert at the edge and refuse values that don't fit, or to keep BigInt in code and write strings to JSON. Tested on PostgreSQL 17.12, postgres.js 4.2.0, node-postgres 8.23.1, okmodel 0.12.2, and Bun 1.4.4. { n : "3" , } string n + 1 = 31 Require…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/omqkhafi/why-does-count-come-back-as-a-string-from-postgres-and-why-cant-json-serialize-a-bigint-1n37

## Related notes
- [[2026-10-08-your-postgres-id-columns-will-run-out-of-numbers-heres-a-10-second-check-and-the-trap-that-hides-it]]
- [[2026-12-20-how-do-i-add-a-not-null-column-to-a-postgres-table-that-already-has-rows]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-18-query-a-csv-file-with-sql-without-setting-up-a-database]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-12-11-mysql-error-1055-when-you-want-the-latest-row-per-group-max-does-not-bring-the-other-columns-with-it]]

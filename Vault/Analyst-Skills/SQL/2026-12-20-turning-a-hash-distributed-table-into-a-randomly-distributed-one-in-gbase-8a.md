---
title: Turning a Hash-Distributed Table Into a Randomly Distributed One in GBase 8a
date: '2026-12-20'
source: https://dev.to/michaelfv/turning-a-hash-distributed-table-into-a-randomly-distributed-one-in-gbase-8a-m14
domain: SQL
relevance: 🟡
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-11-28-which-column-types-can-be-a-hash-distribution-key-in-gbase-8a]]'
- '[[2026-03-15-sql-for-generating-test-data-in-mysql]]'
- '[[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]'
- '[[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]'
- '[[2026-07-26-following-rowids-through-an-oracle-unique-index-update]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
status: unread
---

> **TL;DR:** GBASE's GBase 8a lets you choose how a table is distributed across shards. If a table was created with a hash distribution column and you later want a randomly distributed table, there are a few ways to get there. This n…

## What’s new and why it matters
GBASE's GBase 8a lets you choose how a table is distributed across shards. If a table was created with a hash distribution column and you later want a randomly distributed table, there are a few ways to get there. This note walks through two of them on a gbase database cluster, starting from the simplest and safest. Environment A hash-distributed table whose distribution column is id : gbase > create table t_hash ( id int , name varchar ( 100 ) ) distributed by ( 'id' ) ; Query OK , 0 rows affected ( Elapsed : 00 : 00 : 00.66 ) gbase > show create table t_hash ; +--------+---------------------…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/turning-a-hash-distributed-table-into-a-randomly-distributed-one-in-gbase-8a-m14

## Related notes
- [[2026-11-28-which-column-types-can-be-a-hash-distribution-key-in-gbase-8a]]
- [[2026-03-15-sql-for-generating-test-data-in-mysql]]
- [[2026-11-25-loading-files-with-different-date-formats-per-column-in-gbase-8a]]
- [[2026-12-18-mysql-error-1364-field-id-doesnt-have-a-default-value-the-primary-key-has-no-autoincrement]]
- [[2026-07-26-following-rowids-through-an-oracle-unique-index-update]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]

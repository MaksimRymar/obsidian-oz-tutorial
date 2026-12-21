---
title: 'STRING_AGG and STRING_SPLIT in SQL Server: Lists to Rows and Back'
date: '2026-12-21'
source: https://dev.to/lingamsuyambu/stringagg-and-stringsplit-in-sql-server-lists-to-rows-and-back-5gnn
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-12-sql-server-index-tuning-for-beginners-a-practical-guide]]'
- '[[2026-12-20-change-data-capture-vs-change-tracking-in-sql-server-which-do-you-need]]'
- '[[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]'
- '[[2026-11-22-choosing-the-right-sql-server-data-types-and-why-it-matters-for-performance]]'
- '[[2026-11-29-working-with-json-in-sql-server-openjson-jsonvalue-and-for-json]]'
- '[[2026-11-19-how-to-delete-or-update-millions-of-rows-in-sql-server-safely-batching]]'
status: unread
---

> **TL;DR:** Originally published at SQL & Cloud Lab . This post was drafted with AI assistance. Two small tasks come up constantly in T-SQL: turning many rows into one comma-separated list for a report, and turning a comma-separated…

## What’s new and why it matters
Originally published at SQL & Cloud Lab . This post was drafted with AI assistance. Two small tasks come up constantly in T-SQL: turning many rows into one comma-separated list for a report, and turning a comma-separated string from an application into rows you can join to. For years this meant FOR XML PATH tricks and hand-written split functions. Modern SQL Server has two built-in functions for the job: STRING_AGG and STRING_SPLIT . What the full guide covers STRING_AGG: rows to a list STRING_SPLIT: a list to rows Performance notes Old vs new at a glance Final thoughts Read the full guide on…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/lingamsuyambu/stringagg-and-stringsplit-in-sql-server-lists-to-rows-and-back-5gnn

## Related notes
- [[2026-11-12-sql-server-index-tuning-for-beginners-a-practical-guide]]
- [[2026-12-20-change-data-capture-vs-change-tracking-in-sql-server-which-do-you-need]]
- [[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]
- [[2026-11-22-choosing-the-right-sql-server-data-types-and-why-it-matters-for-performance]]
- [[2026-11-29-working-with-json-in-sql-server-openjson-jsonvalue-and-for-json]]
- [[2026-11-19-how-to-delete-or-update-millions-of-rows-in-sql-server-safely-batching]]

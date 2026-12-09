---
title: Loading millions of documents into Manticore Search fast
date: '2026-12-09'
source: https://dev.to/sanikolaev/loading-millions-of-documents-into-manticore-search-fast-245i
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
- '[[2026-08-31-temp-table-vs-view-in-sql-a-saved-answer-or-a-saved-question]]'
status: unread
---

> **TL;DR:** Originally published on the Manticore Search website on December 8, 2026 Loading millions of documents into Manticore Search fast How to load millions of nginx log lines into a Manticore Search real-time table quickly: b…

## What’s new and why it matters
Originally published on the Manticore Search website on December 8, 2026 Loading millions of documents into Manticore Search fast How to load millions of nginx log lines into a Manticore Search real-time table quickly: bulk_import and its shared pool compared with regular /bulk, SQL and HTTP examples, disk chunk counts, and load and search benchmarks. When you need to load a lot of data into a real-time (RT) table in one go, such as several months of archived logs, regular inserts through INSERT or /bulk are slower than they could be: the table keeps every newly inserted document searchable, a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/sanikolaev/loading-millions-of-documents-into-manticore-search-fast-245i

## Related notes
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]
- [[2026-08-31-temp-table-vs-view-in-sql-a-saved-answer-or-a-saved-question]]

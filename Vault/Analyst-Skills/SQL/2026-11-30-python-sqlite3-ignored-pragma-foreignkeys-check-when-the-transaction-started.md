---
title: Python sqlite3 ignored PRAGMA foreign_keys? Check when the transaction started
date: '2026-11-30'
source: https://dev.to/lena-money/python-sqlite3-ignored-pragma-foreignkeys-check-when-the-transaction-started-2kkk
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]'
- '[[2026-03-26-sqlite-is-enough-for-your-side-project-full-text-search-json-and-wal-mode-included]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-08-06-a-select-only-prompt-is-not-a-sandbox-bounding-agent-generated-sql]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-10-13-how-to-change-a-primary-key-that-foreign-keys-already-point-at]]'
status: unread
---

> **TL;DR:** The SQL schema had a foreign key. The application ran PRAGMA foreign_keys = ON . SQLite still committed a task for project 404, which didn't exist. The order was the problem. In Python 3.12 and later, sqlite3.connect(...…

## What’s new and why it matters
The SQL schema had a foreign key. The application ran PRAGMA foreign_keys = ON . SQLite still committed a task for project 404, which didn't exist. The order was the problem. In Python 3.12 and later, sqlite3.connect(..., autocommit=False) opens a transaction immediately. SQLite ignores changes to PRAGMA foreign_keys while a transaction is open. Set and read back the pragma on each new connection before switching to autocommit=False . The schema can look right while enforcement is off Give the child a NOT NULL column that references the parent. The lab uses a missing parent ID of 404. NULL wou…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/lena-money/python-sqlite3-ignored-pragma-foreignkeys-check-when-the-transaction-started-2kkk

## Related notes
- [[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]
- [[2026-03-26-sqlite-is-enough-for-your-side-project-full-text-search-json-and-wal-mode-included]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-08-06-a-select-only-prompt-is-not-a-sandbox-bounding-agent-generated-sql]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-10-13-how-to-change-a-primary-key-that-foreign-keys-already-point-at]]

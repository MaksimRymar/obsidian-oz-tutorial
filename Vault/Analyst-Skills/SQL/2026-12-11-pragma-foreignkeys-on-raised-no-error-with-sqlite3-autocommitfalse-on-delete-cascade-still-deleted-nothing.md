---
title: PRAGMA foreign_keys = ON raised no error. With sqlite3 autocommit=False, ON
  DELETE CASCADE still deleted nothing
date: '2026-12-11'
source: https://dev.to/lena-money/pragma-foreignkeys-on-raised-no-error-with-sqlite3-autocommitfalse-on-delete-cascade-still-20d
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-30-python-sqlite3-ignored-pragma-foreignkeys-check-when-the-transaction-started]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-12-05-deleting-a-sqlite-mirror-table-nothing-had-read-in-a-year]]'
- '[[2026-09-28-how-i-stream-row-changes-out-of-sqlite-without-touching-the-app-reading-the-wal]]'
status: unread
---

> **TL;DR:** I deleted a user from a SQLite database and the user's sessions stayed behind. The schema said ON DELETE CASCADE , and the connection code ran PRAGMA foreign_keys = ON right after connect() . There was no error anywhere.…

## What’s new and why it matters
I deleted a user from a SQLite database and the user's sessions stayed behind. The schema said ON DELETE CASCADE , and the connection code ran PRAGMA foreign_keys = ON right after connect() . There was no error anywhere. The connection was opened with autocommit=False , the setting the Python docs recommend since 3.12. In that mode the module opens a transaction as soon as the connection exists, and SQLite ignores PRAGMA foreign_keys inside a transaction without saying so. All runs below used Python 3.13.18 with its bundled SQLite 3.53.1 on Linux. Every script starts from a fresh app.db built…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/lena-money/pragma-foreignkeys-on-raised-no-error-with-sqlite3-autocommitfalse-on-delete-cascade-still-20d

## Related notes
- [[2026-11-30-python-sqlite3-ignored-pragma-foreignkeys-check-when-the-transaction-started]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-12-05-deleting-a-sqlite-mirror-table-nothing-had-read-in-a-year]]
- [[2026-09-28-how-i-stream-row-changes-out-of-sqlite-without-touching-the-app-reading-the-wal]]

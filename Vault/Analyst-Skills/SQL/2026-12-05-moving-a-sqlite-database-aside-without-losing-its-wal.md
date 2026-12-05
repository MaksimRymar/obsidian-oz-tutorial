---
title: Moving a SQLite database aside without losing its WAL
date: '2026-12-05'
source: https://dev.to/puritanic/moving-a-sqlite-database-aside-without-losing-its-wal-9pl
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-07-04-why-your-database-index-gets-ignored-and-how-to-design-one-that-isnt]]'
- '[[2026-07-21-my-gitignore-had-a-blanket-rule-one-file-broke-it-and-no-pattern-would-have-caught-that]]'
- '[[2026-12-05-deleting-a-sqlite-mirror-table-nothing-had-read-in-a-year]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
status: unread
---

> **TL;DR:** This one is a note about SQLite in WAL mode, and about a recovery path I wrote for a small on-device store in an iOS app I'm working on, which looked fine in review and still managed to lose a committed transaction in a…

## What’s new and why it matters
This one is a note about SQLite in WAL mode, and about a recovery path I wrote for a small on-device store in an iOS app I'm working on, which looked fine in review and still managed to lose a committed transaction in a test. The setup The app keeps a few settings in a SQLite database opened through GRDB , in WAL mode, which means that on disk the database is three files and not one: store/ store.sqlite # the database itself store.sqlite-wal # committed transactions not yet copied into the database store.sqlite-shm # shared-memory index for the WAL When the app opens the store and finds someth…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/puritanic/moving-a-sqlite-database-aside-without-losing-its-wal-9pl

## Related notes
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-07-04-why-your-database-index-gets-ignored-and-how-to-design-one-that-isnt]]
- [[2026-07-21-my-gitignore-had-a-blanket-rule-one-file-broke-it-and-no-pattern-would-have-caught-that]]
- [[2026-12-05-deleting-a-sqlite-mirror-table-nothing-had-read-in-a-year]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]

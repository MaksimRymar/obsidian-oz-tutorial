---
title: When LOWER makes a SQLite search miss its own text
date: '2026-11-29'
source: https://dev.to/panditshivam/when-lower-makes-a-sqlite-search-miss-its-own-text-5g4d
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-08-how-full-text-search-works-in-pure-python-a-tour-with-whoosh]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
- '[[2026-05-02-ai-sql-assistant-or-mcp-database-server-they-are-not-the-same-thing]]'
- '[[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
status: unread
---

> **TL;DR:** Searching for Été should at least find the book named Été . That is a modest ambition for a search box. Dnote’s new server fix removes a mismatch between Go’s Unicode lowercasing and SQLite’s default ASCII-only conversio…

## What’s new and why it matters
Searching for Été should at least find the book named Été . That is a modest ambition for a search box. Dnote’s new server fix removes a mismatch between Go’s Unicode lowercasing and SQLite’s default ASCII-only conversion. The old path lowercased the search text in Go and used LOWER(label) in SQL. The new path preserves the search text and uses label LIKE ? , retaining literal wildcard escaping. [1] Here is a small Python/SQLite reconstruction of that query behavior. It needs no Dnote installation, server, account or external package. I use Python’s lowercasing for the same accented example; t…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/panditshivam/when-lower-makes-a-sqlite-search-miss-its-own-text-5g4d

## Related notes
- [[2026-08-08-how-full-text-search-works-in-pure-python-a-tour-with-whoosh]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]
- [[2026-05-02-ai-sql-assistant-or-mcp-database-server-they-are-not-the-same-thing]]
- [[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]

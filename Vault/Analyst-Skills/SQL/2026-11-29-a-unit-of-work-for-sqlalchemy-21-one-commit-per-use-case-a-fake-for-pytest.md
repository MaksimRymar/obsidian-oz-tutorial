---
title: 'A Unit of Work for SQLAlchemy 2.1: One Commit per Use Case, a Fake for pytest'
date: '2026-11-29'
source: https://dev.to/gabrielanhaia/a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest-178h
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]'
status: unread
---

> **TL;DR:** Book: Hexagonal Architecture in Python Companion code: hexagonal-python-examples — every listing from the book, free on GitHub My project: Hermes IDE | GitHub — an IDE for developers who ship with Claude Code and other A…

## What’s new and why it matters
Book: Hexagonal Architecture in Python Companion code: hexagonal-python-examples — every listing from the book, free on GitHub My project: Hermes IDE | GitHub — an IDE for developers who ship with Claude Code and other AI coding tools Me: xgabriel.com | GitHub The checkout endpoint returns a 500. The customer retries, gets another 500, and gives up. The next morning support finds two orders from that customer in the admin panel, both pending, and no stock reserved for either. Nothing in the order or stock logic is wrong; three different files each call commit() . Here is the shape that produce…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/gabrielanhaia/a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest-178h

## Related notes
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]

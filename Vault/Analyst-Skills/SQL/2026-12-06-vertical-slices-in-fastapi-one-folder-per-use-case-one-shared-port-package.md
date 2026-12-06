---
title: 'Vertical Slices in FastAPI: One Folder per Use Case, One Shared Port Package'
date: '2026-12-06'
source: https://dev.to/gabrielanhaia/vertical-slices-in-fastapi-one-folder-per-use-case-one-shared-port-package-3cj3
domain: SQL
relevance: 🟡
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
- '[[2026-11-29-a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest]]'
- '[[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]'
- '[[2026-11-07-create-index-concurrently-failed-the-invalid-index-it-left-can-still-tax-every-write]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-10-15-vacuum-full-locks-your-table-the-whole-time-postgres-19s-repack-concurrently-doesnt]]'
- '[[2026-11-02-your-agents-add-foreign-key-stalls-writes-on-two-tables-not-valid-then-validate]]'
status: unread
---

> **TL;DR:** Book: Hexagonal Architecture in Python Companion code: hexagonal-python-examples — every listing from the book, free on GitHub My project: Hermes IDE | GitHub — an IDE for developers who ship with Claude Code and other A…

## What’s new and why it matters
Book: Hexagonal Architecture in Python Companion code: hexagonal-python-examples — every listing from the book, free on GitHub My project: Hermes IDE | GitHub — an IDE for developers who ship with Claude Code and other AI coding tools Me: xgabriel.com | GitHub You add "cancel an order" to a FastAPI service. The pull request touches routers/orders.py , services/order_service.py , repositories/order_repository.py , schemas/orders.py and tests/test_orders.py . That's five files in five folders for one feature, and the reviewer has to open every one of them to see what the feature does. The next f…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gabrielanhaia/vertical-slices-in-fastapi-one-folder-per-use-case-one-shared-port-package-3cj3

## Related notes
- [[2026-11-29-a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest]]
- [[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]
- [[2026-11-07-create-index-concurrently-failed-the-invalid-index-it-left-can-still-tax-every-write]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-10-15-vacuum-full-locks-your-table-the-whole-time-postgres-19s-repack-concurrently-doesnt]]
- [[2026-11-02-your-agents-add-foreign-key-stalls-writes-on-two-tables-not-valid-then-validate]]

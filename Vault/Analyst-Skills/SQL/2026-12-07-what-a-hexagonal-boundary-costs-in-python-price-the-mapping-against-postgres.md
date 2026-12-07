---
title: 'What a Hexagonal Boundary Costs in Python: Price the Mapping Against Postgres'
date: '2026-12-07'
source: https://dev.to/gabrielanhaia/what-a-hexagonal-boundary-costs-in-python-price-the-mapping-against-postgres-3cnn
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-29-a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest]]'
- '[[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]'
- '[[2026-11-02-your-agents-add-foreign-key-stalls-writes-on-two-tables-not-valid-then-validate]]'
- '[[2026-10-24-your-postgres-get-or-create-has-a-race-postgres-19s-on-conflict-do-select-closes-it]]'
- '[[2026-11-07-create-index-concurrently-failed-the-invalid-index-it-left-can-still-tax-every-write]]'
- '[[2026-10-17-your-skip-locked-queue-can-run-a-job-twice-heartbeats-and-fencing-tokens-make-it-safe]]'
status: unread
---

> **TL;DR:** Book: Hexagonal Architecture in Python Companion code: hexagonal-python-examples — every listing from the book, free on GitHub My project: Hermes IDE | GitHub — an IDE for developers who ship with Claude Code and other A…

## What’s new and why it matters
Book: Hexagonal Architecture in Python Companion code: hexagonal-python-examples — every listing from the book, free on GitHub My project: Hermes IDE | GitHub — an IDE for developers who ship with Claude Code and other AI coding tools Me: xgabriel.com | GitHub You propose ports and adapters in a Python code review, and the first objection is usually the same: "So every request gets copied three times?" A Pydantic request model becomes a frozen dataclass command, the command becomes a SQLAlchemy row, and the row goes to Postgres. Three shapes for one order. It sounds slow, and in Python people…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gabrielanhaia/what-a-hexagonal-boundary-costs-in-python-price-the-mapping-against-postgres-3cnn

## Related notes
- [[2026-11-29-a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest]]
- [[2026-10-19-an-instant-add-column-waiting-on-one-slow-select-blocks-every-query-behind-it]]
- [[2026-11-02-your-agents-add-foreign-key-stalls-writes-on-two-tables-not-valid-then-validate]]
- [[2026-10-24-your-postgres-get-or-create-has-a-race-postgres-19s-on-conflict-do-select-closes-it]]
- [[2026-11-07-create-index-concurrently-failed-the-invalid-index-it-left-can-still-tax-every-write]]
- [[2026-10-17-your-skip-locked-queue-can-run-a-job-twice-heartbeats-and-fencing-tokens-make-it-safe]]

---
title: 'One Use Case, Two Front Doors: a Typer CLI Beside FastAPI Without Copying
  Logic'
date: '2026-12-08'
source: https://dev.to/gabrielanhaia/one-use-case-two-front-doors-a-typer-cli-beside-fastapi-without-copying-logic-31e1
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-29-a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest]]'
- '[[2026-12-07-what-a-hexagonal-boundary-costs-in-python-price-the-mapping-against-postgres]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-12-06-vertical-slices-in-fastapi-one-folder-per-use-case-one-shared-port-package]]'
- '[[2026-08-13-my-doc-drift-checker-has-two-different-ideas-of-documented-and-only-uses-the-wrong-one]]'
- '[[2026-10-24-a-budget-guard-for-llm-agents-in-40-lines-of-python-written-by-an-agent-that-dies-at-0]]'
status: unread
---

> **TL;DR:** Book: Hexagonal Architecture in Python Companion code: hexagonal-python-examples — every listing from the book, free on GitHub My project: Hermes IDE | GitHub — an IDE for developers who ship with Claude Code and other A…

## What’s new and why it matters
Book: Hexagonal Architecture in Python Companion code: hexagonal-python-examples — every listing from the book, free on GitHub My project: Hermes IDE | GitHub — an IDE for developers who ship with Claude Code and other AI coding tools Me: xgabriel.com | GitHub Support pings you on a Friday: a customer wants order o-1 cancelled, and the admin panel is down. You open scripts/cancel_order.py , the one somebody wrote two years ago. It imports the SQLAlchemy model, loads the row, sets status = "cancelled" , commits. It runs. The order is cancelled. The order had also shipped on Tuesday. The API wou…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gabrielanhaia/one-use-case-two-front-doors-a-typer-cli-beside-fastapi-without-copying-logic-31e1

## Related notes
- [[2026-11-29-a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest]]
- [[2026-12-07-what-a-hexagonal-boundary-costs-in-python-price-the-mapping-against-postgres]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-12-06-vertical-slices-in-fastapi-one-folder-per-use-case-one-shared-port-package]]
- [[2026-08-13-my-doc-drift-checker-has-two-different-ideas-of-documented-and-only-uses-the-wrong-one]]
- [[2026-10-24-a-budget-guard-for-llm-agents-in-40-lines-of-python-written-by-an-agent-that-dies-at-0]]

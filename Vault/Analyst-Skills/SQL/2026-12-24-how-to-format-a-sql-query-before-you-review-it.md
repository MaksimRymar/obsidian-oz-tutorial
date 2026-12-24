---
title: How to format a SQL query before you review it
date: '2026-12-24'
source: https://dev.to/ameenusman/how-to-format-a-sql-query-before-you-review-it-4oen
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-21-formatting-sql-so-code-reviews-stop-hurting-6-habits-that-help]]'
- '[[2026-12-18-running-sql-with-1-name-and-in-the-browser-three-bugs-hiding-behind-placeholders]]'
- '[[2026-11-06-generic-sql-formatters-dont-know-postgresql-and-it-shows-tags-postgres-sql-tooling-webdev]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-09-diagnostic-findings-or-auto-rewrites-a-gate-for-sql-review-agents]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
status: unread
---

> **TL;DR:** Search for how to format a SQL query and the useful answer is narrower than “make it pretty.” A one-line statement from a log, an ORM dump, or a chat message is hard to review. Formatting is the reading pass. It does not…

## What’s new and why it matters
Search for how to format a SQL query and the useful answer is narrower than “make it pretty.” A one-line statement from a log, an ORM dump, or a chat message is hard to review. Formatting is the reading pass. It does not prove the query is correct. What the formatter actually changes The KeptTools SQL formatter rewrites spacing and keyword case in the browser. Keywords such as SELECT , FROM , JOIN , and WHERE move onto their own lines and are uppercased. Identifiers stay in the case you typed: users does not become USERS . LEFT JOIN stays together as one clause. A function call such as count(o…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ameenusman/how-to-format-a-sql-query-before-you-review-it-4oen

## Related notes
- [[2026-12-21-formatting-sql-so-code-reviews-stop-hurting-6-habits-that-help]]
- [[2026-12-18-running-sql-with-1-name-and-in-the-browser-three-bugs-hiding-behind-placeholders]]
- [[2026-11-06-generic-sql-formatters-dont-know-postgresql-and-it-shows-tags-postgres-sql-tooling-webdev]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-09-diagnostic-findings-or-auto-rewrites-a-gate-for-sql-review-agents]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]

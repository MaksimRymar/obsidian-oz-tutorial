---
title: How an AI Agent Bypasses WHERE 1=1 with WHERE NOT (1=2) — Building an Open-Source
  SQL Firewall & Ctrl+Z Undo Proxy for MCP
date: '2026-12-18'
source: https://dev.to/rolefit_ai/how-an-ai-agent-bypasses-where-11-with-where-not-12-building-an-open-source-sql-firewall--4nb3
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-19-a-read-only-sql-guard-for-llm-generated-queries-with-sqlglot]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
- '[[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]'
- '[[2026-10-15-why-my-database-client-makes-you-review-every-edit-before-it-runs]]'
status: unread
---

> **TL;DR:** Every week brings another post-mortem: someone connects an AI coding agent to a database, puts "NEVER drop or wipe production tables" in the system prompt, and watches the agent bypass the prompt anyway under an error-re…

## What’s new and why it matters
Every week brings another post-mortem: someone connects an AI coding agent to a database, puts "NEVER drop or wipe production tables" in the system prompt, and watches the agent bypass the prompt anyway under an error-recovery loop. System prompts are probabilistic. Databases aren't. So I open-sourced CtrlZ ( ctrlz-mcp , Apache-2.0) — a self-hosted transactional firewall, dry-run diff gateway, and 1-click "Ctrl+Z" undo proxy that wraps your existing PostgreSQL, SQLite, Stripe, or HubSpot stack with zero database migration. Why file checkpoints ( /rewind , StateCLI ) and DB branching ( Dolt / N…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/rolefit_ai/how-an-ai-agent-bypasses-where-11-with-where-not-12-building-an-open-source-sql-firewall--4nb3

## Related notes
- [[2026-10-19-a-read-only-sql-guard-for-llm-generated-queries-with-sqlglot]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
- [[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]
- [[2026-10-15-why-my-database-client-makes-you-review-every-edit-before-it-runs]]

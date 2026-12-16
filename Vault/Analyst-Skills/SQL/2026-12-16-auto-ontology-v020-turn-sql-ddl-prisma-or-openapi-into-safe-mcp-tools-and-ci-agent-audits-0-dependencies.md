---
title: 'auto-ontology v0.2.0: Turn SQL DDL, Prisma, or OpenAPI Into Safe MCP Tools
  and CI Agent Audits (0 Dependencies)'
date: '2026-12-16'
source: https://dev.to/naditu/auto-ontology-v020-turn-sql-ddl-prisma-or-openapi-into-safe-mcp-tools-and-ci-agent-audits-0-o6f
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#library'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-15-preventing-production-catastrophes-why-ai-agents-need-deterministic-database-guardrails]]'
- '[[2026-08-28-an-erd-mcp-server-ai-agents-that-follow-your-naming-standard]]'
- '[[2026-09-01-guardrails-for-ai-written-sql-sandboxing-cost-caps-row-limits-approval-gates]]'
- '[[2026-03-04-agentic-ci-how-i-test-ai-workers-like-services-securely]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
status: unread
---

> **TL;DR:** Every time an engineering team wires an AI agent or Model Context Protocol (MCP) server to a real SQL or ERP database, the same four static-modeling bugs bite them before a single query hits production: Multi-role foreig…

## What’s new and why it matters
Every time an engineering team wires an AI agent or Model Context Protocol (MCP) server to a real SQL or ERP database, the same four static-modeling bugs bite them before a single query hits production: Multi-role foreign keys get collapsed: Naive schema crawlers collapse (SalesOrder, Account) into one unnamed edge, losing the difference between bill_to_id and ship_to_id ( CLIENTREF vs RECVREF in Logo Tiger, VBPA RE vs WE in SAP). Legacy ERP databases omit foreign keys: Columns like warehouse_id or customer_id often have no FOREIGN KEY constraint in the database, forcing LLM agents to guess SQ…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/naditu/auto-ontology-v020-turn-sql-ddl-prisma-or-openapi-into-safe-mcp-tools-and-ci-agent-audits-0-o6f

## Related notes
- [[2026-09-15-preventing-production-catastrophes-why-ai-agents-need-deterministic-database-guardrails]]
- [[2026-08-28-an-erd-mcp-server-ai-agents-that-follow-your-naming-standard]]
- [[2026-09-01-guardrails-for-ai-written-sql-sandboxing-cost-caps-row-limits-approval-gates]]
- [[2026-03-04-agentic-ci-how-i-test-ai-workers-like-services-securely]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]

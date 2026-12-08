---
title: Give Your AI Agent Tools a Permission Manifest
date: '2026-12-08'
source: https://dev.to/binate_ai/give-your-ai-agent-tools-a-permission-manifest-2766
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-06-mcp-vs-custom-rest-tooling-security-and-the-latest-mcp-architecture]]'
- '[[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]'
- '[[2026-10-24-a-budget-guard-for-llm-agents-in-40-lines-of-python-written-by-an-agent-that-dies-at-0]]'
- '[[2026-09-07-like-in-sql-explained-for-beginners]]'
- '[[2026-10-27-ai-agents-can-run-sql-now-where-should-database-teams-draw-the-line]]'
status: unread
---

> **TL;DR:** Most agent frameworks make it easy to hand a model a list of tools. They make it much less obvious how to say which of those tools the agent may use freely, which need a human, and which it should never call in a given c…

## What’s new and why it matters
Most agent frameworks make it easy to hand a model a list of tools. They make it much less obvious how to say which of those tools the agent may use freely, which need a human, and which it should never call in a given context. The result is usually one of two things: an agent with far more power than its job needs, or permission checks scattered across individual tool functions where nobody can see the full picture. A small pattern that helps is a permission manifest: one place that declares, per tool, what the agent is allowed to do. The manifest from enum import Enum class Access ( Enum ) :…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/binate_ai/give-your-ai-agent-tools-a-permission-manifest-2766

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-06-mcp-vs-custom-rest-tooling-security-and-the-latest-mcp-architecture]]
- [[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]
- [[2026-10-24-a-budget-guard-for-llm-agents-in-40-lines-of-python-written-by-an-agent-that-dies-at-0]]
- [[2026-09-07-like-in-sql-explained-for-beginners]]
- [[2026-10-27-ai-agents-can-run-sql-now-where-should-database-teams-draw-the-line]]

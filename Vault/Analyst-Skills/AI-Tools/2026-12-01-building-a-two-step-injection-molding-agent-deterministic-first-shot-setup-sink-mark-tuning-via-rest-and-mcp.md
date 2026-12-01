---
title: 'Building a Two-Step Injection Molding Agent: Deterministic First-Shot Setup
  & Sink-Mark Tuning via REST and MCP'
date: '2026-12-01'
source: https://dev.to/moss_chan_15cdefc01087a6e/building-a-two-step-injection-molding-agent-deterministic-first-shot-setup-sink-mark-tuning-via-21mf
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]'
- '[[2026-10-24-a-budget-guard-for-llm-agents-in-40-lines-of-python-written-by-an-agent-that-dies-at-0]]'
- '[[2026-07-01-ql-ai-database-solutions-building-a-text-to-sql-pipeline-you-can-actually-run]]'
- '[[2026-06-24-why-i-run-ai-locally-instead-of-using-chatgpt-for-client-work]]'
- '[[2026-04-21-how-to-safely-run-ai-generated-code-with-smolvm-open-source-microvm-sandbox]]'
status: unread
---

> **TL;DR:** When developers build AI copilots for manufacturing plants (using Claude, Cursor, Dify, Coze, or OpenAI GPT Actions), the UI and workflow glue are the easy part. The hard part is physics : if an LLM guesses screw stroke…

## What’s new and why it matters
When developers build AI copilots for manufacturing plants (using Claude, Cursor, Dify, Coze, or OpenAI GPT Actions), the UI and workflow glue are the easy part. The hard part is physics : if an LLM guesses screw stroke positions or packing pressures on a 160-ton injection molding press, you get short shots, flash, or damaged tooling. A cleaner architecture separates reasoning/UI (the LLM) from deterministic shop-floor math (a stateful physics API/MCP tool). In this tutorial, we'll walk through a production two-step closed-loop workflow using the AICraft Injection Process API & MCP Server on a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/moss_chan_15cdefc01087a6e/building-a-two-step-injection-molding-agent-deterministic-first-shot-setup-sink-mark-tuning-via-21mf

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]
- [[2026-10-24-a-budget-guard-for-llm-agents-in-40-lines-of-python-written-by-an-agent-that-dies-at-0]]
- [[2026-07-01-ql-ai-database-solutions-building-a-text-to-sql-pipeline-you-can-actually-run]]
- [[2026-06-24-why-i-run-ai-locally-instead-of-using-chatgpt-for-client-work]]
- [[2026-04-21-how-to-safely-run-ai-generated-code-with-smolvm-open-source-microvm-sandbox]]

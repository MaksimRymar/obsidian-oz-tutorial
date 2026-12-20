---
title: 'Agent Graph Engineering, Part 5: Tools and Guardrails'
date: '2026-12-20'
source: https://dev.to/huynguyengl99/agent-graph-engineering-part-5-tools-and-guardrails-b8e
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-12-20-agent-graph-engineering-part-7-human-in-the-loop-not-in-the-graph]]'
- '[[2026-12-08-give-your-ai-agent-tools-a-permission-manifest]]'
- '[[2026-10-09-how-to-test-tool-calling-in-your-ai-agent-one-decision-at-a-time]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]'
status: unread
---

> **TL;DR:** TL;DR Two edges, one idea: constrain the model declaratively rather than by inspecting what it produced. A tool is a function plus metadata, and it signals failure by raising a structured error, never by returning a stri…

## What’s new and why it matters
TL;DR Two edges, one idea: constrain the model declaratively rather than by inspecting what it produced. A tool is a function plus metadata, and it signals failure by raising a structured error, never by returning a string the model has to interpret. An action that cannot be undone needs at-most-once execution, because a crash inside a node re-runs that node. On the other edge, the guardrail that actually works is demarcation, fencing customer-written text as data, not keyword detection, and output screening runs before the human approval gate rather than instead of it. Part 4 covered the agen…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/huynguyengl99/agent-graph-engineering-part-5-tools-and-guardrails-b8e

## Related notes
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-12-20-agent-graph-engineering-part-7-human-in-the-loop-not-in-the-graph]]
- [[2026-12-08-give-your-ai-agent-tools-a-permission-manifest]]
- [[2026-10-09-how-to-test-tool-calling-in-your-ai-agent-one-decision-at-a-time]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]

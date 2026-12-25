---
title: I fine-tuned a 4B model to decide before it writes SQL
date: '2026-12-25'
source: https://dev.to/kushan_dev/i-fine-tuned-a-4b-model-to-decide-before-it-writes-sql-n42
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-08-28-how-to-actually-measure-whether-your-text-to-sql-is-any-good]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-12-21-sql-window-functions-for-beginners-rank-running-total-and-growth]]'
- '[[2026-10-05-i-gave-my-text-to-sql-agent-a-business-glossary-one-version-helped-a-lot-one-did-nothing]]'
- '[[2026-08-27-i-gave-an-llm-the-keys-to-a-multi-tenant-database]]'
status: unread
---

> **TL;DR:** I gave a language model this question about a clinic database: How many appointments are still scheduled for July 2025? The question is clear. The original model, Qwen3.5-4B, still did not answer. It asked whether I mean…

## What’s new and why it matters
I gave a language model this question about a clinic database: How many appointments are still scheduled for July 2025? The question is clear. The original model, Qwen3.5-4B, still did not answer. It asked whether I meant only scheduled appointments or all of them, although the question already says "scheduled". After fine-tuning, the model answered. It wrote this query, and the query ran: SELECT COUNT (*) AS scheduled_appointments FROM appointments WHERE status = 'scheduled' AND scheduled_at BETWEEN '2025-07-01' AND '2025-07-31' The result is 157. The correct number is 160. The column schedul…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kushan_dev/i-fine-tuned-a-4b-model-to-decide-before-it-writes-sql-n42

## Related notes
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-08-28-how-to-actually-measure-whether-your-text-to-sql-is-any-good]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-12-21-sql-window-functions-for-beginners-rank-running-total-and-growth]]
- [[2026-10-05-i-gave-my-text-to-sql-agent-a-business-glossary-one-version-helped-a-lot-one-did-nothing]]
- [[2026-08-27-i-gave-an-llm-the-keys-to-a-multi-tenant-database]]

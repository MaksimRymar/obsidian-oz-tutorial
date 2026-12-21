---
title: 'Receipts or It Didn''t Happen: Verifying What Your AI Agent Actually Did'
date: '2026-12-21'
source: https://dev.to/jagadeeshnagella/receipts-or-it-didnt-happen-verifying-what-your-ai-agent-actually-did-24nk
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#career'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-06-12-why-your-ai-agent-logs-are-not-evidence-and-what-to-do-about-it]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-07-workshop-validate-tool-results-before-they-enter-agent-memory-in-75-minutes]]'
- '[[2026-03-28-the-execution-guard-pattern-for-ai-agents]]'
- '[[2026-03-29-built-an-open-source-reliability-layer-for-ai-agents-three-tools-all-live-zero-infrastructure-cost]]'
- '[[2026-03-13-test-your-ai-agent-like-a-senior-engineer-4-patterns-that-work]]'
status: unread
---

> **TL;DR:** TL;DR Agents don't crash when tools fail — they fabricate. The LLM fills the gap with plausible-sounding output and keeps going. At 5% per-call failure over 8 steps, there's a 34% chance something in your workflow is sil…

## What’s new and why it matters
TL;DR Agents don't crash when tools fail — they fabricate. The LLM fills the gap with plausible-sounding output and keeps going. At 5% per-call failure over 8 steps, there's a 34% chance something in your workflow is silently wrong. Shadow mode runs the full pipeline against production inputs with zero side effects, so you audit before you trust. HMAC receipts are signed by the tool runtime — not the model — making them impossible to forge. Idempotency keys stored in Redis prevent retried tool calls from double-executing. The Replit incident in July 2025 is the clearest example of what actuall…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jagadeeshnagella/receipts-or-it-didnt-happen-verifying-what-your-ai-agent-actually-did-24nk

## Related notes
- [[2026-06-12-why-your-ai-agent-logs-are-not-evidence-and-what-to-do-about-it]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-07-workshop-validate-tool-results-before-they-enter-agent-memory-in-75-minutes]]
- [[2026-03-28-the-execution-guard-pattern-for-ai-agents]]
- [[2026-03-29-built-an-open-source-reliability-layer-for-ai-agents-three-tools-all-live-zero-infrastructure-cost]]
- [[2026-03-13-test-your-ai-agent-like-a-senior-engineer-4-patterns-that-work]]

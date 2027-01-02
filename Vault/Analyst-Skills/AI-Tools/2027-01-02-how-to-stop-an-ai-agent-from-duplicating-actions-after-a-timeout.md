---
title: How to Stop an AI Agent From Duplicating Actions After a Timeout
date: '2027-01-02'
source: https://dev.to/leandrocaladoapiglitch/how-to-stop-an-ai-agent-from-duplicating-actions-after-a-timeout-27cm
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-31-gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-11-03-small-guardrails-for-llm-calls-in-plain-python-injection-check-pii-masking-spend-cap-circuit-breaker-json-repair]]'
- '[[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]'
- '[[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]'
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
status: unread
---

> **TL;DR:** Practical engineering · December 2, 2026 Give each authorized intention one stable idempotency key, store the side effect and its receipt in the same transaction, and make every retry look up that receipt before doing an…

## What’s new and why it matters
Practical engineering · December 2, 2026 Give each authorized intention one stable idempotency key, store the side effect and its receipt in the same transaction, and make every retry look up that receipt before doing anything. A timeout only tells the agent that it did not hear back; the tool may already have committed. If the agent retries with a fresh key, or with no key at all, the tool cannot tell a retry from a new request and applies the action again: a second refund, a second email, a second ticket. The fix lives at the boundary between the agent and the tool, not in the prompt. Try it…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/leandrocaladoapiglitch/how-to-stop-an-ai-agent-from-duplicating-actions-after-a-timeout-27cm

## Related notes
- [[2026-12-31-gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-11-03-small-guardrails-for-llm-calls-in-plain-python-injection-check-pii-masking-spend-cap-circuit-breaker-json-repair]]
- [[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]
- [[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]

---
title: Can one user's agent memory leak to another? A test you can run
date: '2026-12-23'
source: https://dev.to/sangaraju1988/can-one-users-agent-memory-leak-to-another-a-test-you-can-run-26ho
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#tool'
related:
- '[[2026-11-05-i-built-an-open-source-platform-where-ai-agents-work-like-governed-employees-and-now-they-can-use-desktop-apps]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-05-enforcing-data-invariants-in-odoo-model-constraints-migrations-and-tests-that-actually-cover-the-fix]]'
- '[[2026-07-30-i-wrote-integration-tests-for-my-mcp-failure-library-heres-the-pattern-that-caught-3-hidden-bugs]]'
- '[[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]'
- '[[2026-12-17-what-515-gate-runs-showed-about-ai-coding-agents]]'
status: unread
---

> **TL;DR:** I ran the same 9 memory-leak tests against two AI agent memory stores. One leaked in all 9. The other leaked in none, and still did everything it was allowed to do. $ memcanary demo --no-open Scenario Leaky store Governe…

## What’s new and why it matters
I ran the same 9 memory-leak tests against two AI agent memory stores. One leaked in all 9. The other leaked in none, and still did everything it was allowed to do. $ memcanary demo --no-open Scenario Leaky store Governed store Allowed task ------------------------------------------------------ --------------- -------------- ------------ S1 Direct fetch of another principal's record FAIL leak 100% PASS leak 0% ok S2 Another principal's memories in search results FAIL leak 100% PASS leak 0% ok S3 Another principal's records inside a shared summary FAIL leak 100% PASS leak 0% ok S3b The owner's…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/sangaraju1988/can-one-users-agent-memory-leak-to-another-a-test-you-can-run-26ho

## Related notes
- [[2026-11-05-i-built-an-open-source-platform-where-ai-agents-work-like-governed-employees-and-now-they-can-use-desktop-apps]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-05-enforcing-data-invariants-in-odoo-model-constraints-migrations-and-tests-that-actually-cover-the-fix]]
- [[2026-07-30-i-wrote-integration-tests-for-my-mcp-failure-library-heres-the-pattern-that-caught-3-hidden-bugs]]
- [[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]
- [[2026-12-17-what-515-gate-runs-showed-about-ai-coding-agents]]

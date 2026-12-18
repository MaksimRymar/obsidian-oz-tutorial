---
title: 'AI sales agent contention: simulating a shared CRM rate limit with Claude'
date: '2026-12-18'
source: https://dev.to/kimolsen/ai-sales-agent-contention-simulating-a-shared-crm-rate-limit-with-claude-3nod
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#support-analytics'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-09-08-charge-wait-time-to-the-same-job]]'
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
status: unread
---

> **TL;DR:** An AI sales agent that behaves well alone can starve another one that shares its API key. After reading this you'll be able to build a small, deterministic harness that shows it: several Claude agents, one token bucket,…

## What’s new and why it matters
An AI sales agent that behaves well alone can starve another one that shares its API key. After reading this you'll be able to build a small, deterministic harness that shows it: several Claude agents, one token bucket, the same workload under different coordination rules, and numbers you can re-derive from a trace. The question Three agents at an invented B2B software firm use one CRM key. An enrichment agent does bulk work (2 calls per lead, 40 leads). A call agent writes notes (1 call each, 2 new ones a minute). An urgent agent lands deal changes with a deadline (2 calls each, 6 in all). Th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kimolsen/ai-sales-agent-contention-simulating-a-shared-crm-rate-limit-with-claude-3nod

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-09-08-charge-wait-time-to-the-same-job]]
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]

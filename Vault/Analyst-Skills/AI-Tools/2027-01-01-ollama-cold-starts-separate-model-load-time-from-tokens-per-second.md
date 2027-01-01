---
title: 'Ollama Cold Starts: Separate Model Load Time from Tokens per Second'
date: '2027-01-01'
source: https://dev.to/freelaptops/ollama-cold-starts-separate-model-load-time-from-tokens-per-second-2kal
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-12-14-how-to-aggregate-word-error-rate-across-evaluation-batches]]'
- '[[2026-11-18-per-customer-api-limits-in-six-stacks-where-the-check-has-to-run]]'
- '[[2026-09-07-every-extra-hop-buys-another-queue-ticket]]'
- '[[2026-09-09-how-to-use-the-wan-30-api-with-python-a-beginner-tutorial]]'
- '[[2026-12-20-how-do-you-get-reliable-json-output-from-a-self-hosted-llm]]'
- '[[2026-12-28-what-happens-inside-an-llm-when-you-send-a-prompt]]'
status: unread
---

> **TL;DR:** Your first Ollama request after lunch feels slow, yet the next one reports the same tokens per second. Before swapping models, compare two fields in the API response to see how much of the wait went into loading the mode…

## What’s new and why it matters
Your first Ollama request after lunch feels slow, yet the next one reports the same tokens per second. Before swapping models, compare two fields in the API response to see how much of the wait went into loading the model. Two answers at 40 tokens per second Consider two synthetic responses. Both generate 80 tokens in two seconds. One spends three seconds loading the model and the other spends 50 milliseconds. The difference in loading alone is 2.95 seconds, invisible in the generation rate. The Ollama generate API reports durations in nanoseconds. Divide the generated token count by the secon…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/freelaptops/ollama-cold-starts-separate-model-load-time-from-tokens-per-second-2kal

## Related notes
- [[2026-12-14-how-to-aggregate-word-error-rate-across-evaluation-batches]]
- [[2026-11-18-per-customer-api-limits-in-six-stacks-where-the-check-has-to-run]]
- [[2026-09-07-every-extra-hop-buys-another-queue-ticket]]
- [[2026-09-09-how-to-use-the-wan-30-api-with-python-a-beginner-tutorial]]
- [[2026-12-20-how-do-you-get-reliable-json-output-from-a-self-hosted-llm]]
- [[2026-12-28-what-happens-inside-an-llm-when-you-send-a-prompt]]

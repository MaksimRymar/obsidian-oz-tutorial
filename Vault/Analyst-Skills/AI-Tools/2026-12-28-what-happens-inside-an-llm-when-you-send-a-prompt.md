---
title: What Happens Inside an LLM When You Send a Prompt?
date: '2026-12-28'
source: https://dev.to/mukhil_77/what-happens-inside-an-llm-when-you-send-a-prompt-2h5n
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-24-understanding-ai-model-pricing]]'
- '[[2026-06-12-build-a-rag-chatbot-from-scratch-in-about-40-lines-of-python]]'
- '[[2026-11-29-model-an-ai-receptionists-monthly-bill-in-40-lines-of-python-per-minute-vs-per-caller-vs-per-call-pricing]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
status: unread
---

> **TL;DR:** A large language model does one thing: it predicts the next piece of text, then repeats. Everything that looks like reasoning or conversation comes from running that single step over and over, each time adding the chosen…

## What’s new and why it matters
A large language model does one thing: it predicts the next piece of text, then repeats. Everything that looks like reasoning or conversation comes from running that single step over and over, each time adding the chosen piece to the text so far. The journey at a glance Your text → Tokens → Vectors → Transformer layers → Scores for every possible next token ↓ Pick one token (sampling) → add it to the text ↓ Repeat until a stop token or the length limit Step by step 1. Your prompt is assembled The chat you see, with a system message, your message and earlier turns, is flattened into one long se…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mukhil_77/what-happens-inside-an-llm-when-you-send-a-prompt-2h5n

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-24-understanding-ai-model-pricing]]
- [[2026-06-12-build-a-rag-chatbot-from-scratch-in-about-40-lines-of-python]]
- [[2026-11-29-model-an-ai-receptionists-monthly-bill-in-40-lines-of-python-per-minute-vs-per-caller-vs-per-call-pricing]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]

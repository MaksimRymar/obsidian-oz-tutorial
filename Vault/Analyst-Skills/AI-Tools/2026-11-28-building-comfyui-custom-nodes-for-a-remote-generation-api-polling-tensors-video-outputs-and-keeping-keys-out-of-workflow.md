---
title: 'Building ComfyUI custom nodes for a remote generation API: polling, tensors,
  VIDEO outputs and keeping keys out of workflows'
date: '2026-11-28'
source: https://dev.to/vellria/building-comfyui-custom-nodes-for-a-remote-generation-api-polling-tensors-video-outputs-and-20cp
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-11-03-small-guardrails-for-llm-calls-in-plain-python-injection-check-pii-masking-spend-cap-circuit-breaker-json-repair]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-07-16-switch-ai-models-without-rewriting-your-openai-sdk-integration]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
status: unread
---

> **TL;DR:** ComfyUI is usually about running models on your own GPU, but a growing number of node packs call remote APIs instead: the graph stays local, the heavy lifting happens on someone else's hardware. I recently wrote one of t…

## What’s new and why it matters
ComfyUI is usually about running models on your own GPU, but a growing number of node packs call remote APIs instead: the graph stays local, the heavy lifting happens on someone else's hardware. I recently wrote one of these, comfyui-vellria , which wraps Vellria, a hosted image and video generation API ( vellria.com ). It is MIT licensed and small (five short Python modules), so it makes a decent case study. This post walks through the parts that took the most thought. None of it is specific to one API; if you are wrapping any job-based HTTP service in ComfyUI nodes, the same problems show up…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/vellria/building-comfyui-custom-nodes-for-a-remote-generation-api-polling-tensors-video-outputs-and-20cp

## Related notes
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-11-03-small-guardrails-for-llm-calls-in-plain-python-injection-check-pii-masking-spend-cap-circuit-breaker-json-repair]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-07-16-switch-ai-models-without-rewriting-your-openai-sdk-integration]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]

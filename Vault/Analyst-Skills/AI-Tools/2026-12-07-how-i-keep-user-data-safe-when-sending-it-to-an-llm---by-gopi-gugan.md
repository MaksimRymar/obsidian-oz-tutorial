---
title: How I Keep User Data Safe When Sending It to an LLM - By Gopi Gugan
date: '2026-12-07'
source: https://dev.to/gopigugan/how-i-keep-user-data-safe-when-sending-it-to-an-llm-by-gopi-gugan-37d7
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]'
- '[[2026-04-03-i-built-a-pii-detection-api-with-zero-ai-cost-pure-regex]]'
- '[[2026-10-22-ollama-run-llms-locally-and-swap-them-into-your-app-with-one-baseurl-change]]'
- '[[2026-06-24-why-i-run-ai-locally-instead-of-using-chatgpt-for-client-work]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
status: unread
---

> **TL;DR:** I'm Gopi Gugan, a software engineer building AI features with FastAPI, Postgres/pgvector, and React/TypeScript. You can find more of my work at gopigugan.ca . Every time my app calls an LLM, it sends data somewhere I don…

## What’s new and why it matters
I'm Gopi Gugan, a software engineer building AI features with FastAPI, Postgres/pgvector, and React/TypeScript. You can find more of my work at gopigugan.ca . Every time my app calls an LLM, it sends data somewhere I don't fully control. That's the deal with hosted models — and it's the part I think about hardest before any prompt ever goes out. Here's how I keep user data safe when it crosses that boundary. Assume every prompt leaves your system The first mindset shift is treating an LLM call like an API call to a third party, because that's what it is. I assume anything in the prompt could b…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/gopigugan/how-i-keep-user-data-safe-when-sending-it-to-an-llm-by-gopi-gugan-37d7

## Related notes
- [[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]
- [[2026-04-03-i-built-a-pii-detection-api-with-zero-ai-cost-pure-regex]]
- [[2026-10-22-ollama-run-llms-locally-and-swap-them-into-your-app-with-one-baseurl-change]]
- [[2026-06-24-why-i-run-ai-locally-instead-of-using-chatgpt-for-client-work]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]

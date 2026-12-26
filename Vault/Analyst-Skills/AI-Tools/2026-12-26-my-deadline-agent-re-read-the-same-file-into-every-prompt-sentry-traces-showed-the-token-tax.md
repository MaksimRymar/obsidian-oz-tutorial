---
title: My deadline agent re-read the same file into every prompt — Sentry traces showed
  the token tax
date: '2026-12-26'
source: https://dev.to/punkrock77eth/my-deadline-agent-re-read-the-same-file-into-every-prompt-sentry-traces-showed-the-token-tax-2lfj
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-12-03-the-token-saver-i-vetted-and-never-installed]]'
- '[[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]'
- '[[2026-10-28-i-built-an-ai-phone-agent-the-voice-was-never-what-made-it-sound-fake]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-09-07-every-extra-hop-buys-another-queue-ticket]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
status: unread
---

> **TL;DR:** This is a submission for the Sentry Agent Tracing Challenge What I Built Deadline Sentinel guards my hackathon and bounty deadlines. It is a small tool-calling agent with one rule: the model narrates, deterministic tools…

## What’s new and why it matters
This is a submission for the Sentry Agent Tracing Challenge What I Built Deadline Sentinel guards my hackathon and bounty deadlines. It is a small tool-calling agent with one rule: the model narrates, deterministic tools do the arithmetic, so "hours left" numbers are never hallucinated. Ask it what needs attention and it calls urgency_report , then answers most-urgent-first. It runs on a free hosted model ( nvidia/nemotron-3.5-lightning:free via OpenRouter) or fully local on Ollama. Code (MIT): https://github.com/punkrock77-eth/sentry-deadline-sentinel Demo (70s, real run, v1 vs v2): https://g…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/punkrock77eth/my-deadline-agent-re-read-the-same-file-into-every-prompt-sentry-traces-showed-the-token-tax-2lfj

## Related notes
- [[2026-12-03-the-token-saver-i-vetted-and-never-installed]]
- [[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]
- [[2026-10-28-i-built-an-ai-phone-agent-the-voice-was-never-what-made-it-sound-fake]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-09-07-every-extra-hop-buys-another-queue-ticket]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]

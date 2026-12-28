---
title: I told my coding agent the same thing twice, so I built a harness that remembers
date: '2026-12-28'
source: https://dev.to/balaji_lakshmanan/i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers-53lb
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-07-18-im-not-a-real-developer-so-i-built-my-app-the-simplest-way-possible]]'
- '[[2026-08-20-build-a-50-line-harness-to-test-whether-a-free-model-endpoint-can-fix-broken-json]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-07-07-i-turned-a-claude-code-only-web-reader-into-a-normal-mcp-server]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
status: unread
---

> **TL;DR:** In January I started building a product with an AI agent writing the code and me making the decisions. The agent was fast, but every session started from zero. I would reject something, explain why, watch it get fixed, a…

## What’s new and why it matters
In January I started building a product with an AI agent writing the code and me making the decisions. The agent was fast, but every session started from zero. I would reject something, explain why, watch it get fixed, and meet the same mistake days later in a different file. So I began keeping my rejections. Each became a short rule with its reason. That helped, but an agent can read a rule and still break it. The rules that mattered most had to become checks, which run whether or not anyone remembers them. That work is now public as IntelliRig . How it works, with one example You correct the…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/balaji_lakshmanan/i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers-53lb

## Related notes
- [[2026-07-18-im-not-a-real-developer-so-i-built-my-app-the-simplest-way-possible]]
- [[2026-08-20-build-a-50-line-harness-to-test-whether-a-free-model-endpoint-can-fix-broken-json]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-07-07-i-turned-a-claude-code-only-web-reader-into-a-normal-mcp-server]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]

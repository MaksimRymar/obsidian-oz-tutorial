---
title: 'Context: everything your AI can see'
date: '2027-01-01'
source: https://dev.to/umar_farook_25cf6a3883609/context-everything-your-ai-can-see-17j7
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-24-new-advancements-in-generative-ai]]'
- '[[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]'
status: unread
---

> **TL;DR:** Last time, we gave our agent a tiny memory: a Python list. It remembers our name now. I also said we'd give it a calculator next. We will. But I started peeling and found one more layer before it. It was hiding inside th…

## What’s new and why it matters
Last time, we gave our agent a tiny memory: a Python list. It remembers our name now. I also said we'd give it a calculator next. We will. But I started peeling and found one more layer before it. It was hiding inside that list. Every message we send goes into it. Every reply goes into it. And the harness sends the whole list to the model, every single time. For a chat with four messages, who cares. But what about the chat you've kept open since morning? And here's the catch. A model is a bit like a brain: it can only take in a limited amount at once. That limit has a name, and it's today's on…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/umar_farook_25cf6a3883609/context-everything-your-ai-can-see-17j7

## Related notes
- [[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-24-new-advancements-in-generative-ai]]
- [[2026-04-17-maybe-this-is-how-open-source-apps-are-born]]

---
title: 'Streaming in the ChatGPT and Claude APIs: how to get a response in pieces'
date: '2026-12-23'
source: https://dev.to/pemius/streaming-in-the-chatgpt-and-claude-apis-how-to-get-a-response-in-pieces-m0j
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-07-15-build-your-first-mcp-server-in-python-give-claude-your-own-notes]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]'
- '[[2026-12-05-putting-a-time-limit-on-batch-writes-in-a-plsql-api]]'
- '[[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]'
status: unread
---

> **TL;DR:** Without streaming the user stares at an empty screen until the model has generated the whole answer: for an 800-token response that is 5–15 seconds of silence. With streaming the first words appear after 300–600 millisec…

## What’s new and why it matters
Without streaming the user stares at an empty screen until the model has generated the whole answer: for an 800-token response that is 5–15 seconds of silence. With streaming the first words appear after 300–600 milliseconds. Below: how to switch it on, what actually comes over the wire, and where the traps are. What SSE is and why not WebSocket Streaming in language-model APIs runs on Server-Sent Events — an ordinary HTTP response that does not close straight away but is gradually appended to. The format is simple: data: <json> lines separated by a blank line. WebSocket is not needed here: th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/pemius/streaming-in-the-chatgpt-and-claude-apis-how-to-get-a-response-in-pieces-m0j

## Related notes
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-07-15-build-your-first-mcp-server-in-python-give-claude-your-own-notes]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]
- [[2026-12-05-putting-a-time-limit-on-batch-writes-in-a-plsql-api]]
- [[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]

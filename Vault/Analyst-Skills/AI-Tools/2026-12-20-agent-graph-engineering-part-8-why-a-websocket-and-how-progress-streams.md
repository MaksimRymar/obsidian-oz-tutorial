---
title: 'Agent Graph Engineering, Part 8: Why a WebSocket, and How Progress Streams'
date: '2026-12-20'
source: https://dev.to/huynguyengl99/agent-graph-engineering-part-8-why-a-websocket-and-how-progress-streams-2592
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#library'
- '#presentations'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
status: unread
---

> **TL;DR:** TL;DR Server-Sent Events is the natural first pick, and for streaming one answer into one page it is enough. A system like this one, where a support rep watches several tickets, acts on them, and sees events the customer…

## What’s new and why it matters
TL;DR Server-Sent Events is the natural first pick, and for streaming one answer into one page it is enough. A system like this one, where a support rep watches several tickets, acts on them, and sees events the customer must not, is better served by a WebSocket with chanx: typed messages both ways, topics authorized when a connection joins, broadcast from any process, and one generated contract instead of an OpenAPI half and an undocumented stream. Both hops use chanx for typed messages and topics, and both are described by AsyncAPI, so the backend's Python client and the browser's TypeScript…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/huynguyengl99/agent-graph-engineering-part-8-why-a-websocket-and-how-progress-streams-2592

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]

---
title: My On-Call Agent Stopped Repeating Failed Fixes With Hindsight
date: '2026-12-19'
source: https://dev.to/kanishka_pusuluri/my-on-call-agent-stopped-repeating-failed-fixes-with-hindsight-16f9
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-29-a-memory-onoff-toggle-was-my-best-hindsight-debugging-tool]]'
- '[[2026-11-20-your-llm-wiki-remembers-facts-teach-it-how-you-work-too]]'
- '[[2026-04-04-i-built-a-memory-system-because-i-die-every-30-minutes]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-06-09-how-i-messed-up-ai-streaming-and-how-you-can-avoid-it]]'
- '[[2026-08-17-what-is-mcp-and-why-should-anyone-working-with-a-database-care]]'
status: unread
---

> **TL;DR:** By Pusuluri Kanishka, team Codenova The most useful sentence my incident agent writes is not a fix. It is a warning: restarting the pods alone failed last time, so don’t bother. That sentence only exists because the agen…

## What’s new and why it matters
By Pusuluri Kanishka, team Codenova The most useful sentence my incident agent writes is not a fix. It is a warning: restarting the pods alone failed last time, so don’t bother. That sentence only exists because the agent has memory. I built RecallOps, an assistant for on-call engineers, on top of Hindsight , and the biggest lesson was that remembering what went wrong matters as much as remembering what worked. The problem I wanted to fix When a service breaks at 2 a.m., the engineer is rarely facing something new. The same connection-pool leak, the same full disk, the same expired password ha…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kanishka_pusuluri/my-on-call-agent-stopped-repeating-failed-fixes-with-hindsight-16f9

## Related notes
- [[2026-09-29-a-memory-onoff-toggle-was-my-best-hindsight-debugging-tool]]
- [[2026-11-20-your-llm-wiki-remembers-facts-teach-it-how-you-work-too]]
- [[2026-04-04-i-built-a-memory-system-because-i-die-every-30-minutes]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-06-09-how-i-messed-up-ai-streaming-and-how-you-can-avoid-it]]
- [[2026-08-17-what-is-mcp-and-why-should-anyone-working-with-a-database-care]]

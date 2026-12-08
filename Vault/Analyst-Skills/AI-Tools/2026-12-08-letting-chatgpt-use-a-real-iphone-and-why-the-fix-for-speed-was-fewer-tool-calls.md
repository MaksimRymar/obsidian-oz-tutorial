---
title: Letting ChatGPT use a real iPhone, and why the fix for speed was fewer tool
  calls
date: '2026-12-08'
source: https://dev.to/opfrags/letting-chatgpt-use-a-real-iphone-and-why-the-fix-for-speed-was-fewer-tool-calls-2828
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]'
- '[[2026-10-28-i-built-an-ai-phone-agent-the-voice-was-never-what-made-it-sound-fake]]'
- '[[2026-11-03-small-guardrails-for-llm-calls-in-plain-python-injection-check-pii-masking-spend-cap-circuit-breaker-json-repair]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-11-16-debugging-an-iphone-from-windows-over-usb-screenshots-and-logs-with-python]]'
- '[[2026-10-26-modo-tortuga-a-local-gemma-that-turns-a-30-item-to-do-list-into-three-tiny-first-steps]]'
status: unread
---

> **TL;DR:** I wanted my assistant to actually use my phone: open WhatsApp, read a chat, check a setting, reply. Not a simulator. The phone in my pocket. So I built Tumaloop , a self-hosted Python MCP server that drives a physical iP…

## What’s new and why it matters
I wanted my assistant to actually use my phone: open WhatsApp, read a chat, check a setting, reply. Not a simulator. The phone in my pocket. So I built Tumaloop , a self-hosted Python MCP server that drives a physical iPhone through Appium's WebDriverAgent (WDA), reached privately over Tailscale. ChatGPT or Claude connect to it like any other MCP server. Getting it to work was the easy part. Getting it to feel fast took most of the time, and the biggest win had nothing to do with the phone. The relay is the bottleneck, not the phone Every tool call from ChatGPT costs roughly 3 to 5 seconds of…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/opfrags/letting-chatgpt-use-a-real-iphone-and-why-the-fix-for-speed-was-fewer-tool-calls-2828

## Related notes
- [[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]
- [[2026-10-28-i-built-an-ai-phone-agent-the-voice-was-never-what-made-it-sound-fake]]
- [[2026-11-03-small-guardrails-for-llm-calls-in-plain-python-injection-check-pii-masking-spend-cap-circuit-breaker-json-repair]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-11-16-debugging-an-iphone-from-windows-over-usb-screenshots-and-logs-with-python]]
- [[2026-10-26-modo-tortuga-a-local-gemma-that-turns-a-30-item-to-do-list-into-three-tiny-first-steps]]

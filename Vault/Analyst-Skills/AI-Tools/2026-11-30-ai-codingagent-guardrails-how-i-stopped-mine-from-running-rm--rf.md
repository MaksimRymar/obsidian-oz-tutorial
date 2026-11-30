---
title: 'AI-CodingAgent Guardrails: How I Stopped Mine From Running rm -rf'
date: '2026-11-30'
source: https://dev.to/shivang_4857/ai-codingagent-guardrailshow-i-stopped-mine-from-running-rm-rf-387p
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
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-06-exit-code-0-is-a-lie-7-ways-my-unattended-automation-silently-did-nothing]]'
- '[[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]'
- '[[2026-10-25-prompt-injection-and-pii-how-i-built-guardrails-in-langgraph]]'
- '[[2026-09-08-give-the-model-one-json-job-run-everything-else-yourself]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** I'm building an AI coding agent — an LLM that writes code and runs shell commands on its own, inside a sandbox. Hand one a terminal and it will eventually run something destructive like rm -rf . This is a first-principle…

## What’s new and why it matters
I'm building an AI coding agent — an LLM that writes code and runs shell commands on its own, inside a sandbox. Hand one a terminal and it will eventually run something destructive like rm -rf . This is a first-principles guide to the guardrails that keep an autonomous AI agent from wrecking your machine: command allowlists, blocking shell metacharacters, path confinement, approval gating, and prompt-injection defense. It started the day I gave my agent a real terminal. Its very first instinct was rm -rf . Nothing personal — it just didn't know any better. That's when I learned the one rule th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/shivang_4857/ai-codingagent-guardrailshow-i-stopped-mine-from-running-rm-rf-387p

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-06-exit-code-0-is-a-lie-7-ways-my-unattended-automation-silently-did-nothing]]
- [[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]
- [[2026-10-25-prompt-injection-and-pii-how-i-built-guardrails-in-langgraph]]
- [[2026-09-08-give-the-model-one-json-job-run-everything-else-yourself]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

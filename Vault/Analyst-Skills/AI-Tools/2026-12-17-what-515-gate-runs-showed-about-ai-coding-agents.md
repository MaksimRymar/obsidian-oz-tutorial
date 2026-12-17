---
title: What 515 gate runs showed about AI coding agents
date: '2026-12-17'
source: https://dev.to/snodo/what-515-gate-runs-showed-about-ai-coding-agents-4ppg
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#tool'
related:
- '[[2026-10-29-keelyard-making-ai-coding-agents-prove-their-work]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-10-07-a-terminal-bench-task-frontier-agents-could-not-pass]]'
- '[[2026-07-30-i-wrote-integration-tests-for-my-mcp-failure-library-heres-the-pattern-that-caught-3-hidden-bugs]]'
- '[[2026-10-22-ollama-run-llms-locally-and-swap-them-into-your-app-with-one-baseurl-change]]'
- '[[2026-11-05-i-built-an-open-source-platform-where-ai-agents-work-like-governed-employees-and-now-they-can-use-desktop-apps]]'
status: unread
---

> **TL;DR:** AI coding agents are quick and confident, and they will sometimes report a task as finished while a test is failing, or while the change has drifted outside the task. I wanted evidence that work was done before it merged…

## What’s new and why it matters
AI coding agents are quick and confident, and they will sometimes report a task as finished while a test is failing, or while the change has drifted outside the task. I wanted evidence that work was done before it merged, so I built snodo, an open-source engine that runs the checks inside the agent's own work loop. How the loop works You describe your development process as a YAML protocol with three parts: Modes : the stages of your process, each with an explicit tool set. A producer can't merge, and a reviewer can't edit. Validators : checks that run before and after the agent works. Each re…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/snodo/what-515-gate-runs-showed-about-ai-coding-agents-4ppg

## Related notes
- [[2026-10-29-keelyard-making-ai-coding-agents-prove-their-work]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-10-07-a-terminal-bench-task-frontier-agents-could-not-pass]]
- [[2026-07-30-i-wrote-integration-tests-for-my-mcp-failure-library-heres-the-pattern-that-caught-3-hidden-bugs]]
- [[2026-10-22-ollama-run-llms-locally-and-swap-them-into-your-app-with-one-baseurl-change]]
- [[2026-11-05-i-built-an-open-source-platform-where-ai-agents-work-like-governed-employees-and-now-they-can-use-desktop-apps]]

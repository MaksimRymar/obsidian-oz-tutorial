---
title: What Sentry Agent Tracing showed me about my issue triage agent
date: '2026-12-19'
source: https://dev.to/beingrealfrank/what-sentry-agent-tracing-showed-me-about-my-issue-triage-agent-4idk
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]'
- '[[2026-08-19-the-arabic-pdf-bug-was-never-in-my-code-it-was-the-library-version]]'
- '[[2026-10-07-a-terminal-bench-task-frontier-agents-could-not-pass]]'
- '[[2026-12-06-aoc-2026---day-5-rhythmic-factory]]'
- '[[2026-10-24-a-budget-guard-for-llm-agents-in-40-lines-of-python-written-by-an-agent-that-dies-at-0]]'
status: unread
---

> **TL;DR:** This is a submission for the DEV x Sentry Agent Tracing Challenge What I Built An issue triage agent. It reads the open issues of a public GitHub repo, asks Claude (Haiku, called through the claude CLI in print mode) to…

## What’s new and why it matters
This is a submission for the DEV x Sentry Agent Tracing Challenge What I Built An issue triage agent. It reads the open issues of a public GitHub repo, asks Claude (Haiku, called through the claude CLI in print mode) to classify each one (bug, feature or question, severity 1 to 5, next action), and prints the result. It is meant for maintainers who want a first pass over the issue list. The harness is about 130 lines of Python with the Sentry SDK; it has two modes, naive and batched , so the traces can show what a slow agent looks like and what the fix changes. Demo Video: https://youtu.be/l3W…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/beingrealfrank/what-sentry-agent-tracing-showed-me-about-my-issue-triage-agent-4idk

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]
- [[2026-08-19-the-arabic-pdf-bug-was-never-in-my-code-it-was-the-library-version]]
- [[2026-10-07-a-terminal-bench-task-frontier-agents-could-not-pass]]
- [[2026-12-06-aoc-2026---day-5-rhythmic-factory]]
- [[2026-10-24-a-budget-guard-for-llm-agents-in-40-lines-of-python-written-by-an-agent-that-dies-at-0]]

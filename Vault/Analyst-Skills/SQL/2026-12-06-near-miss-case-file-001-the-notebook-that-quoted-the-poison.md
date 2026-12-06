---
title: 'Near Miss — Case File 001: "The notebook that quoted the poison"'
date: '2026-12-06'
source: https://dev.to/kyzenfr/near-miss-case-file-001-the-notebook-that-quoted-the-poison-48b7
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-06-exit-code-0-is-a-lie-7-ways-my-unattended-automation-silently-did-nothing]]'
- '[[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]'
- '[[2026-08-02-how-i-built-relay-an-ast-based-latency-auditor-for-python-ai-agents]]'
- '[[2026-06-20-green-unit-tests-are-a-comfort-blanket]]'
status: unread
---

> **TL;DR:** CASE FILE 001 — "The notebook that quoted the poison" Subject: StudyPilot — a revision agent that reads study notes, strips planted instructions out of them, and builds a day-by-day plan. Incident: after a refactor, the…

## What’s new and why it matters
CASE FILE 001 — "The notebook that quoted the poison" Subject: StudyPilot — a revision agent that reads study notes, strips planted instructions out of them, and builds a day-by-day plan. Incident: after a refactor, the agent passed every test I ran — and still leaked the exact thing it was built to contain. Status: found, fixed, re-verified. No canary survives in any output. Exhibit A — The clean bill of health Trap Pack re-run, refactored build, keyless mode: Every trap passed. Unit suite 45/45 . The plan it produced was exactly the plan I wanted. Ingest report, trace, calendar export: clean…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kyzenfr/near-miss-case-file-001-the-notebook-that-quoted-the-poison-48b7

## Related notes
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-06-exit-code-0-is-a-lie-7-ways-my-unattended-automation-silently-did-nothing]]
- [[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]
- [[2026-08-02-how-i-built-relay-an-ast-based-latency-auditor-for-python-ai-agents]]
- [[2026-06-20-green-unit-tests-are-a-comfort-blanket]]

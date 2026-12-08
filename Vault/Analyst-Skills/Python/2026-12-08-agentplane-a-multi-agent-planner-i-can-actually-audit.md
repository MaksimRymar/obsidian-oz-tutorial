---
title: 'AgentPlane: a multi-agent planner I can actually audit'
date: '2026-12-08'
source: https://dev.to/ericgitangu/agentplane-a-multi-agent-planner-i-can-actually-audit-3476
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
- '[[2026-09-09-six-tables-out-of-260]]'
- '[[2026-07-30-langchain-for-absolute-beginners---part-6-debugging-observing-agents-with-langsmith]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-09-08-dynamodb-for-data-engineers-single-table-design-streams-s3-export]]'
- '[[2026-11-01-getting-only-the-new-dois-from-the-crossref-api-every-day-dates-cursors-and-rate-limits]]'
status: unread
---

> **TL;DR:** I built AgentPlane to answer one question I keep getting in system-design conversations: show me a system you designed under real constraints, and defend it. Not a CRUD app with a nice theme. Something with agents, real…

## What’s new and why it matters
I built AgentPlane to answer one question I keep getting in system-design conversations: show me a system you designed under real constraints, and defend it. Not a CRUD app with a nice theme. Something with agents, real failure modes, and a cost model I can explain. AgentPlane is a Plane-style issue tracker with a LangGraph supervisor in the middle. You write an epic, click decompose, and three workers turn it into estimated, assigned sub-issues that stream back to the board as each one finishes. Decomposer, then estimator, then assigner. The interesting parts are not the happy path. They are…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ericgitangu/agentplane-a-multi-agent-planner-i-can-actually-audit-3476

## Related notes
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]
- [[2026-09-09-six-tables-out-of-260]]
- [[2026-07-30-langchain-for-absolute-beginners---part-6-debugging-observing-agents-with-langsmith]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-09-08-dynamodb-for-data-engineers-single-table-design-streams-s3-export]]
- [[2026-11-01-getting-only-the-new-dois-from-the-crossref-api-every-day-dates-cursors-and-rate-limits]]

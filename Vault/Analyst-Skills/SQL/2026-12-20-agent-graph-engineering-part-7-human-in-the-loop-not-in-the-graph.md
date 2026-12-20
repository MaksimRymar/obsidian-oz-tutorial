---
title: 'Agent Graph Engineering, Part 7: Human in the Loop, Not in the Graph'
date: '2026-12-20'
source: https://dev.to/huynguyengl99/agent-graph-engineering-part-7-human-in-the-loop-not-in-the-graph-d3e
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-19-final-weeks-of-gsoc]]'
- '[[2026-11-08-48-hour-field-notes-same-prompt-two-json-shapes-and-a-validator-that-passed-both]]'
status: unread
---

> **TL;DR:** TL;DR interrupt() is LangGraph's answer for stopping to ask a person, and it is the right one for a notebook or a script. On a product its rules all come from one thing: what gets saved is a position in your code. Rename…

## What’s new and why it matters
TL;DR interrupt() is LangGraph's answer for stopping to ask a person, and it is the right one for a notebook or a script. On a product its rules all come from one thing: what gets saved is a position in your code. Rename a node a thread is waiting at and the docs say the run fails. It does not. The resume returns having done nothing, and the reply is never sent. Both designs save something; the question is what it describes. The other way saves how far the work got, which makes the statuses a state machine you wrote: the run ends, the answer arrives as a new one, and an entry router reads the…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/huynguyengl99/agent-graph-engineering-part-7-human-in-the-loop-not-in-the-graph-d3e

## Related notes
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-19-final-weeks-of-gsoc]]
- [[2026-11-08-48-hour-field-notes-same-prompt-two-json-shapes-and-a-validator-that-passed-both]]

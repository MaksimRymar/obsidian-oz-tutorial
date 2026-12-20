---
title: 'Agent Graph Engineering, Part 10: Tracing a Run, and What It Cost'
date: '2026-12-20'
source: https://dev.to/huynguyengl99/agent-graph-engineering-part-10-tracing-a-run-and-what-it-cost-3fcl
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-10-28-i-built-an-ai-phone-agent-the-voice-was-never-what-made-it-sound-fake]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-27-i-built-an-ai-agent-that-snapshots-every-edit-and-runs-your-tests-before-it-says-done]]'
status: unread
---

> **TL;DR:** TL;DR Wrap every graph node in an OpenTelemetry span and Pydantic AI's model-call spans nest underneath it, so a run reads as the tree of steps it was. One more attribute on the run span groups runs into the conversation…

## What’s new and why it matters
TL;DR Wrap every graph node in an OpenTelemetry span and Pydantic AI's model-call spans nest underneath it, so a run reads as the tree of steps it was. One more attribute on the run span groups runs into the conversation they belong to, in order, with its bill. Two details took me the longest. Spans finish innermost-first, so a model call is exported before the span that says which run it belongs to, and an exporter that looks for the parent loses every model call without an error. And a span holds customer text, so what leaves your machine has to be decided on purpose: here everything stays i…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/huynguyengl99/agent-graph-engineering-part-10-tracing-a-run-and-what-it-cost-3fcl

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-10-28-i-built-an-ai-phone-agent-the-voice-was-never-what-made-it-sound-fake]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-27-i-built-an-ai-agent-that-snapshots-every-edit-and-runs-your-tests-before-it-says-done]]

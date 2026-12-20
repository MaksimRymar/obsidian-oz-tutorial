---
title: 'Agent Graph Engineering, Part 9: Practices for Both Services'
date: '2026-12-20'
source: https://dev.to/huynguyengl99/agent-graph-engineering-part-9-practices-for-both-services-45ca
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-12-08-give-your-ai-agent-tools-a-permission-manifest]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-08-07-my-mcp-tools-docstring-promised-limit-1-100-passing--1-returned-almost-everything-not-nothing]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
status: unread
---

> **TL;DR:** TL;DR The architecture posts are no use if the code inside each service is sloppy. On the business side: authorize in two layers because a scoped queryset still lets an owner destroy their own record, choose serializers…

## What’s new and why it matters
TL;DR The architecture posts are no use if the code inside each service is sloppy. On the business side: authorize in two layers because a scoped queryset still lets an owner destroy their own record, choose serializers per action, default your enums to the safe value, and let a polymorphic model become a discriminated union the frontend can exhaust. Make base.py the production-safe settings and dev.py the one that loosens them. On the agent side: build agents per request rather than at import, and respect import-time ordering because tracing has to exist before the first model call. Eight pos…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/huynguyengl99/agent-graph-engineering-part-9-practices-for-both-services-45ca

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-12-08-give-your-ai-agent-tools-a-permission-manifest]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-08-07-my-mcp-tools-docstring-promised-limit-1-100-passing--1-returned-almost-everything-not-nothing]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]

---
title: Build a Multilingual Support Agent That Knows When to Hand Off
date: '2026-12-15'
source: https://dev.to/lingwei_zheng_297dc7de04d/build-a-multilingual-support-agent-that-knows-when-to-hand-off-4fj7
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-14-test-the-next-effect-not-just-the-first-tool-call]]'
- '[[2026-09-09-how-to-implement-a-saas-sms-otp-api-for-useu-login-2026-retry-rules]]'
- '[[2026-09-21-build-bilingual-document-search-with-devup-ai-embeddings-reranking-and-answers-with-sources]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]'
- '[[2026-09-30-passwordless-phone-login-sms-otp-cooldown-and-max-attempts]]'
status: unread
---

> **TL;DR:** A fluent support reply can quote the wrong return window when retrieval finds an expired policy. For a returns-window question, the order determines the policy and the shopper’s language determines the reply template. Ma…

## What’s new and why it matters
A fluent support reply can quote the wrong return window when retrieval finds an expired policy. For a returns-window question, the order determines the policy and the shopper’s language determines the reply template. Make those two decisions separately so the assistant can hand off a case when the order or policy is unclear. This example separates language and intent detection from policy selection. It uses fictional rules and produces either a template decision backed by one policy revision or a reason to route the case to a person. Give each policy an effective period Store a stable policy…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/lingwei_zheng_297dc7de04d/build-a-multilingual-support-agent-that-knows-when-to-hand-off-4fj7

## Related notes
- [[2026-09-14-test-the-next-effect-not-just-the-first-tool-call]]
- [[2026-09-09-how-to-implement-a-saas-sms-otp-api-for-useu-login-2026-retry-rules]]
- [[2026-09-21-build-bilingual-document-search-with-devup-ai-embeddings-reranking-and-answers-with-sources]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]
- [[2026-09-30-passwordless-phone-login-sms-otp-cooldown-and-max-attempts]]

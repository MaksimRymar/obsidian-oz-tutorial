---
title: How I measure whether a RAG system knows when to stay silent
date: '2027-01-01'
source: https://dev.to/marcos_lozina/how-i-measure-whether-a-rag-system-knows-when-to-stay-silent-2hlp
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-27-do-you-need-a-blockchain-ten-years-of-banking-already-answered]]'
- '[[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]'
status: unread
---

> **TL;DR:** Most RAG demos show the answers. Very few show what happens when the question is not in the documents. For regulated data, that case matters more than any answer. A system that invents a plausible clause from a law it ne…

## What’s new and why it matters
Most RAG demos show the answers. Very few show what happens when the question is not in the documents. For regulated data, that case matters more than any answer. A system that invents a plausible clause from a law it never ingested is worse than no system at all. The problem I was solving I built an on-premise regulatory Q&A system: FastAPI, PostgreSQL with pgvector, Ollama for local generation and embeddings, all designed to run inside one server with no outbound traffic: the code only calls local services, telemetry is disabled in the image, and egress blocking is enforced at the server fir…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/marcos_lozina/how-i-measure-whether-a-rag-system-knows-when-to-stay-silent-2hlp

## Related notes
- [[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-27-do-you-need-a-blockchain-ten-years-of-banking-already-answered]]
- [[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]

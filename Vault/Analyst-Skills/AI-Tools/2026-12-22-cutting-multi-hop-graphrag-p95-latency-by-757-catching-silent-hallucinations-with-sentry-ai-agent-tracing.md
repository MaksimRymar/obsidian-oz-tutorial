---
title: Cutting Multi-Hop GraphRAG P95 Latency by 75.7% & Catching Silent Hallucinations
  with Sentry AI Agent Tracing
date: '2026-12-22'
source: https://dev.to/mandhan_63/cutting-multi-hop-graphrag-p95-latency-by-757-catching-silent-hallucinations-with-sentry-ai-jna
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-12-19-how-i-gave-our-incident-agent-real-memory-with-hindsight]]'
- '[[2026-12-19-what-sentry-agent-tracing-showed-me-about-my-issue-triage-agent]]'
- '[[2026-06-01-how-i-built-a-zero-token-memory-layer-for-llms-and-why-it-outperforms-vector-store-approaches]]'
- '[[2026-08-02-how-i-built-relay-an-ast-based-latency-auditor-for-python-ai-agents]]'
- '[[2026-04-06-i-built-an-open-source-finops-layer-for-genai-apis-real-time-usd-cost-per-otel-span-multi-tenant-isolation-zero-prompt-l]]'
- '[[2026-11-10-my-ai-agent-refunded-customers-twice-the-idempotency-key-was-there]]'
status: unread
---

> **TL;DR:** This is a submission for the Sentry Agent Tracing Challenge What I Built During a SEV-1 production outage, the microservice throwing a 503 error is rarely the service that caused the incident—it is often two dependency h…

## What’s new and why it matters
This is a submission for the Sentry Agent Tracing Challenge What I Built During a SEV-1 production outage, the microservice throwing a 503 error is rarely the service that caused the incident—it is often two dependency hops downstream from an authentication service that rotated signing keys without a grace period or a storage controller that hit firmware throttling. Standard dense-only vector RAG fails on these incidents for two reasons: Multi-Hop Blindness : The downstream payment topology doc ( CheckoutPaymentService ) and the upstream key-lifecycle spec ( AuthTokenService ) share zero overl…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mandhan_63/cutting-multi-hop-graphrag-p95-latency-by-757-catching-silent-hallucinations-with-sentry-ai-jna

## Related notes
- [[2026-12-19-how-i-gave-our-incident-agent-real-memory-with-hindsight]]
- [[2026-12-19-what-sentry-agent-tracing-showed-me-about-my-issue-triage-agent]]
- [[2026-06-01-how-i-built-a-zero-token-memory-layer-for-llms-and-why-it-outperforms-vector-store-approaches]]
- [[2026-08-02-how-i-built-relay-an-ast-based-latency-auditor-for-python-ai-agents]]
- [[2026-04-06-i-built-an-open-source-finops-layer-for-genai-apis-real-time-usd-cost-per-otel-span-multi-tenant-isolation-zero-prompt-l]]
- [[2026-11-10-my-ai-agent-refunded-customers-twice-the-idempotency-key-was-there]]

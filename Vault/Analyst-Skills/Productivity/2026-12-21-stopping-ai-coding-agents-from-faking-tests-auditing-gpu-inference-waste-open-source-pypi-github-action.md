---
title: 'Stopping AI Coding Agents from Faking Tests & Auditing GPU Inference Waste:
  Open-Source PyPI + GitHub Action'
date: '2026-12-21'
source: https://dev.to/physmatlab/stopping-ai-coding-agents-from-faking-tests-auditing-gpu-inference-waste-open-source-pypi--3g6l
domain: Productivity
relevance: 🔴
tags:
- '#feature'
- '#library'
- '#productivity'
- '#python'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-31-turning-any-website-into-clean-llm-ready-markdown-for-ai-rag-pipelines-in-python]]'
- '[[2026-03-04-agentic-ci-how-i-test-ai-workers-like-services-securely]]'
- '[[2026-04-15-microsoft-agent-framework-10-build-ai-agents-in-net-and-python]]'
- '[[2026-03-29-built-an-open-source-reliability-layer-for-ai-agents-three-tools-all-live-zero-infrastructure-cost]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
status: unread
---

> **TL;DR:** When autonomous coding agents get stuck on a failing test, two silent failure modes show up repeatedly in real repos: (1) weakening assertions or swallowing exceptions ( except Exception: pass ) to turn CI green, and (2)…

## What’s new and why it matters
When autonomous coding agents get stuck on a failing test, two silent failure modes show up repeatedly in real repos: (1) weakening assertions or swallowing exceptions ( except Exception: pass ) to turn CI green, and (2) shipping unprofiled inference loops that sit far below hardware roofline. We packaged our deterministic checks into lightweight open-source tools (zero heavy dependencies) and a CI GitHub Action: code-ratchet (PyPI) : pip install code-ratchet Pure Python AST ratchet that blocks weakened test assertions, silent exception swallowing, cyclic imports, and hidden complexity blowups…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/physmatlab/stopping-ai-coding-agents-from-faking-tests-auditing-gpu-inference-waste-open-source-pypi--3g6l

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-31-turning-any-website-into-clean-llm-ready-markdown-for-ai-rag-pipelines-in-python]]
- [[2026-03-04-agentic-ci-how-i-test-ai-workers-like-services-securely]]
- [[2026-04-15-microsoft-agent-framework-10-build-ai-agents-in-net-and-python]]
- [[2026-03-29-built-an-open-source-reliability-layer-for-ai-agents-three-tools-all-live-zero-infrastructure-cost]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]

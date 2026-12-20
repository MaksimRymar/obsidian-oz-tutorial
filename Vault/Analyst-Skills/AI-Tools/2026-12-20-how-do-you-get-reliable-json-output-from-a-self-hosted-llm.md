---
title: How do you get reliable JSON output from a self-hosted LLM?
date: '2026-12-20'
source: https://dev.to/viswaretas_kotra/how-do-you-get-reliable-json-output-from-a-self-hosted-llm-2ob6
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#python'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-06-22-how-i-cut-my-llm-api-bill-by-80-with-a-simple-router]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-11-02-gliner2-vs-an-llm-i-tested-both-on-640-labelled-examples]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
status: unread
---

> **TL;DR:** Use constrained decoding: pass a JSON schema through response_format in vLLM or SGLang, so the engine only lets the model pick tokens that keep the output valid, and still describe the schema in the prompt. When you serv…

## What’s new and why it matters
Use constrained decoding: pass a JSON schema through response_format in vLLM or SGLang, so the engine only lets the model pick tokens that keep the output valid, and still describe the schema in the prompt. When you serve a model yourself on Nodus, for example as a vLLM Job on an NVIDIA H100 SXM listed at $2.60/hr on the Nodus pricing page , turning it on is one request field, not a separate service. It removes parse failures, but it cannot save an answer cut off by max_tokens or fix a schema that allows the wrong thing. Prompting alone ("reply only in JSON") works most of the time, and "most…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/viswaretas_kotra/how-do-you-get-reliable-json-output-from-a-self-hosted-llm-2ob6

## Related notes
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-06-22-how-i-cut-my-llm-api-bill-by-80-with-a-simple-router]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-11-02-gliner2-vs-an-llm-i-tested-both-on-640-labelled-examples]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]

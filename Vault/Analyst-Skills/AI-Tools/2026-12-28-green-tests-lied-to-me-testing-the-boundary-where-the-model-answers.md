---
title: 'Green tests lied to me: testing the boundary where the model answers'
date: '2026-12-28'
source: https://dev.to/juniorsir/green-tests-lied-to-me-testing-the-boundary-where-the-model-answers-519p
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-10-17-i-added-a-fourth-shard-in-python-and-75-of-the-keys-moved]]'
- '[[2026-08-01-my-mcp-servers-two-api-helpers-had-zero-except-blocks-every-bad-call-crashed-with-a-raw-urllib-traceback]]'
- '[[2026-09-10-openai-compatible-is-a-spectrum-not-a-boolean-heres-an-11-check-conformance-suite]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-07-02-beyond-tryexcept-advanced-exception-handling-patterns-every-ai-engineer-should-know]]'
status: unread
---

> **TL;DR:** My test suite was fully green, 78 tests, and I still did not trust the app, because every test mocked the model with clean, perfect answers. Real models return broken JSON, empty strings, and answers that are almost righ…

## What’s new and why it matters
My test suite was fully green, 78 tests, and I still did not trust the app, because every test mocked the model with clean, perfect answers. Real models return broken JSON, empty strings, and answers that are almost right. The fake that only says yes My first fake client always returned perfect JSON, every single time: class PerfectClient : def complete ( self , prompt ) : return '{"answer": "everything is fine"}' Tests against a fake like this only prove the happy path. They prove my code can handle the answer I imagined, in the exact shape I imagined it. They say nothing about what happens w…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/juniorsir/green-tests-lied-to-me-testing-the-boundary-where-the-model-answers-519p

## Related notes
- [[2026-10-17-i-added-a-fourth-shard-in-python-and-75-of-the-keys-moved]]
- [[2026-08-01-my-mcp-servers-two-api-helpers-had-zero-except-blocks-every-bad-call-crashed-with-a-raw-urllib-traceback]]
- [[2026-09-10-openai-compatible-is-a-spectrum-not-a-boolean-heres-an-11-check-conformance-suite]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-07-02-beyond-tryexcept-advanced-exception-handling-patterns-every-ai-engineer-should-know]]

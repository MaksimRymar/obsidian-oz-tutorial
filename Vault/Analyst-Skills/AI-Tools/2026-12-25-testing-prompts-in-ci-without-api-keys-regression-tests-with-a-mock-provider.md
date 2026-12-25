---
title: 'Testing prompts in CI without API keys: regression tests with a mock provider'
date: '2026-12-25'
source: https://dev.to/metraflaxtechpng/testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider-4727
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
related:
- '[[2026-12-23-keeping-a-local-llm-python-cli-testable-without-downloading-a-model]]'
- '[[2026-04-22-your-pytest-retries-are-lying-to-you-the-hidden-cost-of---reruns-and-the-plugin-i-wrote-so-i-could-actually-see-what-my-]]'
- '[[2026-04-22-i-kept-forgetting-to-delete-my-venvs-so-i-built-a-gui-for-it]]'
- '[[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]'
- '[[2026-11-03-small-guardrails-for-llm-calls-in-plain-python-injection-check-pii-masking-spend-cap-circuit-breaker-json-repair]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
status: unread
---

> **TL;DR:** I kept tweaking prompts and only noticing later that an older case had started failing. So I wrote a small CLI, prompttest, that treats prompts like code: cases live in YAML next to the prompt, and you run them like any…

## What’s new and why it matters
I kept tweaking prompts and only noticing later that an older case had started failing. So I wrote a small CLI, prompttest, that treats prompts like code: cases live in YAML next to the prompt, and you run them like any other test. The part I actually use most is the mock provider. It returns canned replies, so the suite runs in CI with no API key and no network. You can check that your cases, variables and assertions are wired up correctly before you spend anything on real model calls. Heads up: the prompttest name on PyPI belongs to a different project. Install this one from GitHub: python -…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/metraflaxtechpng/testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider-4727

## Related notes
- [[2026-12-23-keeping-a-local-llm-python-cli-testable-without-downloading-a-model]]
- [[2026-04-22-your-pytest-retries-are-lying-to-you-the-hidden-cost-of---reruns-and-the-plugin-i-wrote-so-i-could-actually-see-what-my-]]
- [[2026-04-22-i-kept-forgetting-to-delete-my-venvs-so-i-built-a-gui-for-it]]
- [[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]
- [[2026-11-03-small-guardrails-for-llm-calls-in-plain-python-injection-check-pii-masking-spend-cap-circuit-breaker-json-repair]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]

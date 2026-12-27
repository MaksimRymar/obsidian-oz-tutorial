---
title: The Permission Was True When My AI Agent Checked. It Wasn't When the Email
  Landed.
date: '2026-12-27'
source: https://dev.to/kenielzep97/the-permission-was-true-when-my-ai-agent-checked-it-wasnt-when-the-email-landed-2k6b
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-08-20-a-benchmark-is-only-as-good-as-the-model-you-use-to-grade-it]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-07-21-my-gitignore-had-a-blanket-rule-one-file-broke-it-and-no-pattern-would-have-caught-that]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
status: unread
---

> **TL;DR:** This is a submission for the Sentry Agent Tracing Challenge Old build. The commit returned 0.884 ms after its deadline. Accepted: 1. Final build. The commit returned 0.013 ms after its deadline. Accepted: 0. In the first…

## What’s new and why it matters
This is a submission for the Sentry Agent Tracing Challenge Old build. The commit returned 0.884 ms after its deadline. Accepted: 1. Final build. The commit returned 0.013 ms after its deadline. Accepted: 0. In the first trace, our agent's send landed 0.884 milliseconds after its permission ran out, and the system accepted it. In the second, the same kind of send landed 13 microseconds late on the build we fixed. Nothing went out. Both runs used a real model and a deadline of 88.867 ms. Nothing was paused or staged. Sentry's monitor caught the first one by itself. What I Built sentry-still-tru…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kenielzep97/the-permission-was-true-when-my-ai-agent-checked-it-wasnt-when-the-email-landed-2k6b

## Related notes
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-08-20-a-benchmark-is-only-as-good-as-the-model-you-use-to-grade-it]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-07-21-my-gitignore-had-a-blanket-rule-one-file-broke-it-and-no-pattern-would-have-caught-that]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]

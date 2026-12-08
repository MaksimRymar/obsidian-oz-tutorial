---
title: 'Streamft 1.2.2: a one-line crash fix that made a diagnostic real'
date: '2026-12-08'
source: https://dev.to/mycute_97b39c4e34027570f9/streamft-122-a-one-line-crash-fix-that-made-a-diagnostic-real-5ah3
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#tool'
related:
- '[[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]'
- '[[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]'
- '[[2026-04-16-codeclone-b5-structural-review-that-finally-knows-what-your-tests-cover]]'
- '[[2026-09-17-project-memory-is-not-chat-history-a-tiny-handoff-layer-for-ai-agents]]'
- '[[2026-08-30-give-your-agent-patch-a-determinism-budget-seed-locked-properties-pinned-fixtures-a-freeze-registry]]'
- '[[2026-07-30-i-wrote-integration-tests-for-my-mcp-failure-library-heres-the-pattern-that-caught-3-hidden-bugs]]'
status: unread
---

> **TL;DR:** Streamft 1.2.2 is a small patch release, but it fixes a real failure mode: streamft cpu could abort on a malformed SFT row before printing the drop report. The bug The 1.2.1 release added SFT drop diagnostics: longer_tha…

## What’s new and why it matters
Streamft 1.2.2 is a small patch release, but it fixes a real failure mode: streamft cpu could abort on a malformed SFT row before printing the drop report. The bug The 1.2.1 release added SFT drop diagnostics: longer_than_seq , prompt_mismatch , empty_mask and invalid_row . The GPU path used the shared sft_schedule helper and handled malformed rows. The CPU path still filtered rows with a bare list comprehension, so one bad row raised ValueError and the run stopped before reporting anything. That also made the changelog claim "invalid_row is reported by streamft cpu " unreachable in practice.…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/mycute_97b39c4e34027570f9/streamft-122-a-one-line-crash-fix-that-made-a-diagnostic-real-5ah3

## Related notes
- [[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]
- [[2026-11-25-how-to-find-duplicate-rows-in-mysql-before-they-break-your-app]]
- [[2026-04-16-codeclone-b5-structural-review-that-finally-knows-what-your-tests-cover]]
- [[2026-09-17-project-memory-is-not-chat-history-a-tiny-handoff-layer-for-ai-agents]]
- [[2026-08-30-give-your-agent-patch-a-determinism-budget-seed-locked-properties-pinned-fixtures-a-freeze-registry]]
- [[2026-07-30-i-wrote-integration-tests-for-my-mcp-failure-library-heres-the-pattern-that-caught-3-hidden-bugs]]

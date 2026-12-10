---
title: A merge commit has no diff of its own, so our risk classifier saw an empty
  file list and guessed
date: '2026-12-10'
source: https://dev.to/ilya_mozerov_867dbdd91feb/a-merge-commit-has-no-diff-of-its-own-so-our-risk-classifier-saw-an-empty-file-list-and-guessed-1gii
domain: Productivity
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#productivity'
- '#python'
- '#tool'
related:
- '[[2026-12-03-the-token-saver-i-vetted-and-never-installed]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]'
status: unread
---

> **TL;DR:** Mishe is a set of agents that maintain a long-running Linux host. Every commit made in its repository is given a risk label before it lands: routine for docs and tests, dispatch-path or delivery-path for code that routes…

## What’s new and why it matters
Mishe is a set of agents that maintain a long-running Linux host. Every commit made in its repository is given a risk label before it lands: routine for docs and tests, dispatch-path or delivery-path for code that routes work or moves a release, ordinary for everything else. The cheapest labels are decided by rules over the changed file paths. Only what the rules cannot settle goes to a language model, and only what the model cannot settle goes to a person. The point of the arrangement is that the model is paid for in wall-clock time, so anything a deterministic rule can decide should never re…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/ilya_mozerov_867dbdd91feb/a-merge-commit-has-no-diff-of-its-own-so-our-risk-classifier-saw-an-empty-file-list-and-guessed-1gii

## Related notes
- [[2026-12-03-the-token-saver-i-vetted-and-never-installed]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]

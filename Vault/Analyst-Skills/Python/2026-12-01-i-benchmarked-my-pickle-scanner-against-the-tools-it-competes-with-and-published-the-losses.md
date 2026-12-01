---
title: I benchmarked my pickle scanner against the tools it competes with and published
  the losses
date: '2026-12-01'
source: https://dev.to/sunwukhan/i-benchmarked-my-pickle-scanner-against-the-tools-it-competes-with-and-published-the-losses-4i7f
domain: Python
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-30-your-model-archive-can-carry-a-program-check-members-by-their-bytes]]'
- '[[2026-08-13-my-doc-drift-checker-has-two-different-ideas-of-documented-and-only-uses-the-wrong-one]]'
- '[[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-03-know-what-your-agents-tools-can-do-to-you-scanning-mcp-servers-before-you-install-them]]'
status: unread
---

> **TL;DR:** The short version: my tool does not win its own benchmark I maintain pickle-sentry , a scanner for unsafe pickle deserialization in Python code and ML data files. Version 0.5.0 went live on GitHub and PyPI on Nov 30, 202…

## What’s new and why it matters
The short version: my tool does not win its own benchmark I maintain pickle-sentry , a scanner for unsafe pickle deserialization in Python code and ML data files. Version 0.5.0 went live on GitHub and PyPI on Nov 30, 2026. Before writing anything promotional about it, I ran it against the scanners it competes with, on a corpus built from the malicious test fixtures those scanners ship in their own repositories: 96 malicious files and 24 benign ones, benchmarked Nov 26, 2026. Static modes only, default settings for every tool. Tool Malicious caught Benign falsely flagged Picklescan 92 / 96 0 /…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/sunwukhan/i-benchmarked-my-pickle-scanner-against-the-tools-it-competes-with-and-published-the-losses-4i7f

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-30-your-model-archive-can-carry-a-program-check-members-by-their-bytes]]
- [[2026-08-13-my-doc-drift-checker-has-two-different-ideas-of-documented-and-only-uses-the-wrong-one]]
- [[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-03-know-what-your-agents-tools-can-do-to-you-scanning-mcp-servers-before-you-install-them]]

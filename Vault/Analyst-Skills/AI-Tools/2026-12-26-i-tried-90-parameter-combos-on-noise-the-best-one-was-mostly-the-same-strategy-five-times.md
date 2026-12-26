---
title: I tried 90 parameter combos on noise. The "best" one was mostly the same strategy
  five times.
date: '2026-12-26'
source: https://dev.to/javadzareei/i-tried-90-parameter-combos-on-noise-the-best-one-was-mostly-the-same-strategy-five-times-132o
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]'
- '[[2026-08-27-a-longmemeval-s-number-you-can-reproduce]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-10-21-after-455-parameter-sets-a-t-stat-of-218-means-nothing]]'
status: unread
---

> **TL;DR:** I generated pure noise, ran a 90-pair SMA crossover grid on it, and the best combination looked good. That part is known: try enough things and the winner is luck. The part I had not measured is how many of those 90 trie…

## What’s new and why it matters
I generated pure noise, ran a 90-pair SMA crossover grid on it, and the best combination looked good. That part is known: try enough things and the winner is luck. The part I had not measured is how many of those 90 tries were actually different strategies. The independent-tries bound is too generous If 90 tries were independent, best-of-10 should reach about sqrt(2 ln 10) / sqrt(2 ln 90) ≈ 72% of best-of-90. In the run, best-of-10 reached 15.8 of 23.5, about 67%. Neighbouring SMA pairs share most of their signals, so the effective number of tries is below 90 — but by how much? Counting cluste…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/javadzareei/i-tried-90-parameter-combos-on-noise-the-best-one-was-mostly-the-same-strategy-five-times-132o

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]
- [[2026-08-27-a-longmemeval-s-number-you-can-reproduce]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-10-21-after-455-parameter-sets-a-t-stat-of-218-means-nothing]]

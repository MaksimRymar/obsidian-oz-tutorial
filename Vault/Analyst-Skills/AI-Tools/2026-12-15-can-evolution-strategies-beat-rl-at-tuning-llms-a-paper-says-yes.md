---
title: Can evolution strategies beat RL at tuning LLMs? A paper says yes
date: '2026-12-15'
source: https://dev.to/noaman/can-evolution-strategies-beat-rl-at-tuning-llms-a-paper-says-yes-1mcj
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#python'
- '#tool'
related:
- '[[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-08-27-a-longmemeval-s-number-you-can-reproduce]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]'
status: unread
---

> **TL;DR:** Originally published on theforloops . A paper at ICML 2026 says you can fine-tune an LLM without backpropagation, by nudging the weights with random noise and keeping what scores well, and that this "evolution strategies…

## What’s new and why it matters
Originally published on theforloops . A paper at ICML 2026 says you can fine-tune an LLM without backpropagation, by nudging the weights with random noise and keeping what scores well, and that this "evolution strategies" (ES) recipe beats reinforcement learning on the tasks the authors tried. The numbers in the paper are real and, on its own tests, ES wins. But the tests are narrow, and when we ran the same algorithm on a toy problem, plain gradients crushed it. Both facts matter if you're deciding whether to care. The paper is Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforceme…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/noaman/can-evolution-strategies-beat-rl-at-tuning-llms-a-paper-says-yes-1mcj

## Related notes
- [[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-08-27-a-longmemeval-s-number-you-can-reproduce]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]

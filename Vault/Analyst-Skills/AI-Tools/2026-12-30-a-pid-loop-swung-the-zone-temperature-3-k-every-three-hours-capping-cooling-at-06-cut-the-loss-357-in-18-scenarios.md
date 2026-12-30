---
title: A PID loop swung the zone temperature 3 K every three hours. Capping cooling
  at 0.6 cut the loss 35.7% in 18 scenarios
date: '2026-12-30'
source: https://dev.to/kaelbuilds/a-pid-loop-swung-the-zone-temperature-3-k-every-three-hours-capping-cooling-at-06-cut-the-loss-54me
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-26-what-to-do-after-missing-study-days-six-re-planning-rules-compared-for-a-claude-and-osfoundry-study-plan]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-10-05-daylight-left-an-offline-sunset-clock-that-tells-you-where-to-go-before-dark]]'
- '[[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-09-09-six-tables-out-of-260]]'
status: unread
---

> **TL;DR:** The NeurIPS 2026 Smart Buildings competition on Kaggle asks for a controller that runs a 39-zone building for 30 simulated days, 8,640 steps, on CPU with no internet access. A submission takes about six hours to grade, f…

## What’s new and why it matters
The NeurIPS 2026 Smart Buildings competition on Kaggle asks for a controller that runs a 39-zone building for 30 simulated days, 8,640 steps, on CPU with no internet access. A submission takes about six hours to grade, five are allowed per day, and the competition closes on 16 January 2027. The metric is the mean absolute error of the episode's mean step reward against zero, so lower is better. Every term of the reward is a penalty: r = 0.6 × comfort regret − 0.2 × energy − 0.2 × carbon, each normalised to [0, 1]. A controller that never leaves the comfort band and burns nothing would score 0.…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kaelbuilds/a-pid-loop-swung-the-zone-temperature-3-k-every-three-hours-capping-cooling-at-06-cut-the-loss-54me

## Related notes
- [[2026-12-26-what-to-do-after-missing-study-days-six-re-planning-rules-compared-for-a-claude-and-osfoundry-study-plan]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-10-05-daylight-left-an-offline-sunset-clock-that-tells-you-where-to-go-before-dark]]
- [[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-09-09-six-tables-out-of-260]]

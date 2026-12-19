---
title: 'The t table I actually use: two-tailed, generated with SciPy'
date: '2026-12-19'
source: https://dev.to/keypadmath/the-t-table-i-actually-use-two-tailed-generated-with-scipy-23m5
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
- '[[2026-12-17-i-track-the-hooks-of-20-instagram-creators-every-week-for-under-1-n8n-google-sheets]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]'
- '[[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
status: unread
---

> **TL;DR:** Every stats course hands out a t table. Half the time I can't tell at a glance whether its columns are one-tailed or two-tailed, and the other half it stops at 30 degrees of freedom and says "use z after that", which is…

## What’s new and why it matters
Every stats course hands out a t table. Half the time I can't tell at a glance whether its columns are one-tailed or two-tailed, and the other half it stops at 30 degrees of freedom and says "use z after that", which is how people end up with confidence intervals that are too narrow. So I generated my own, two-tailed throughout, with SciPy. Here is the code, the table, and a worked example of the mistake it prevents. The code from scipy import stats alphas = [ 0.20 , 0.10 , 0.05 , 0.02 , 0.01 , 0.001 ] # two-tailed dfs = list ( range ( 1 , 31 ) ) + [ 40 , 50 , 60 , 80 , 100 , 120 ] for df in d…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/keypadmath/the-t-table-i-actually-use-two-tailed-generated-with-scipy-23m5

## Related notes
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]
- [[2026-12-17-i-track-the-hooks-of-20-instagram-creators-every-week-for-under-1-n8n-google-sheets]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]
- [[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]

---
title: I tested ChatGPT and Claude on a one-line hyperbola problem. Both flipped a
  local max into a global min.
date: '2026-12-24'
source: https://dev.to/peter_ma/i-tested-chatgpt-and-claude-on-a-one-line-hyperbola-problem-both-flipped-a-local-max-into-a-global-5do2
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#tool'
related:
- '[[2026-06-16-sql-or-python-the-line-is-sharper-than-you-think-with-code]]'
- '[[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]'
- '[[2026-10-05-daylight-left-an-offline-sunset-clock-that-tells-you-where-to-go-before-dark]]'
- '[[2026-05-31-i-didnt-have-a-pc-for-my-database-class-so-i-built-my-own-t-sql-sandbox-in-the-browser]]'
- '[[2026-08-19-the-arabic-pdf-bug-was-never-in-my-code-it-was-the-library-version]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
status: unread
---

> **TL;DR:** Last week I threw a short first-year calculus problem at a few frontier chat models to see how well they hold up on boundary constraints: Find the point P ( x , y ) on the first-quadrant branch of x y = 1 ( x > 0 ) close…

## What’s new and why it matters
Last week I threw a short first-year calculus problem at a few frontier chat models to see how well they hold up on boundary constraints: Find the point P ( x , y ) on the first-quadrant branch of x y = 1 ( x > 0 ) closest to A ( 2.5 , 2.5 ) . Every plain-text run I tried wrote super tidy LaTeX, pointed at the y = x symmetry line, and answered P ( 1 , 1 ) with distance 3 2 ​ /2 ≈ 2.1213 . That answer is wrong. Worse, at A ( 2.5 , 2.5 ) , the point ( 1 , 1 ) is not even a local minimum anymore. It is a local maximum. Where the symmetry intuition quietly breaks Replace ( 2.5 , 2.5 ) with a gener…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/peter_ma/i-tested-chatgpt-and-claude-on-a-one-line-hyperbola-problem-both-flipped-a-local-max-into-a-global-5do2

## Related notes
- [[2026-06-16-sql-or-python-the-line-is-sharper-than-you-think-with-code]]
- [[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]
- [[2026-10-05-daylight-left-an-offline-sunset-clock-that-tells-you-where-to-go-before-dark]]
- [[2026-05-31-i-didnt-have-a-pc-for-my-database-class-so-i-built-my-own-t-sql-sandbox-in-the-browser]]
- [[2026-08-19-the-arabic-pdf-bug-was-never-in-my-code-it-was-the-library-version]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]

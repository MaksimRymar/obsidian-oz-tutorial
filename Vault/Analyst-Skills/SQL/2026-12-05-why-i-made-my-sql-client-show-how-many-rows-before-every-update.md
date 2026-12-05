---
title: Why I made my SQL client show "how many rows" before every UPDATE
date: '2026-12-05'
source: https://dev.to/yamasan_7f66ea2bfb5d94fdf/why-i-made-my-sql-client-show-how-many-rows-before-every-update-24l7
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-08-20-read-only-by-design-letting-ai-explore-your-database-without-the-risk-of-writes]]'
- '[[2026-10-15-why-my-database-client-makes-you-review-every-edit-before-it-runs]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
- '[[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]'
status: unread
---

> **TL;DR:** Heads-up first This article was written by AI (Claude) ; I reviewed it and published it. The app, VeqSQL , is an experiment toward AI-driven development . I decide the specs and the design; AI does most of the implementa…

## What’s new and why it matters
Heads-up first This article was written by AI (Claude) ; I reviewed it and published it. The app, VeqSQL , is an experiment toward AI-driven development . I decide the specs and the design; AI does most of the implementation and testing. I'm building a SQL client called VeqSQL . The idea is simple: it stops you before you run something you can't undo. This post explains what "stopping" means in practice. The mistake I want to prevent UPDATE orders SET status = 'Shipped' ; That's an UPDATE with the WHERE forgotten. Even if you notice the instant you press Run, every row has already been rewritt…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/yamasan_7f66ea2bfb5d94fdf/why-i-made-my-sql-client-show-how-many-rows-before-every-update-24l7

## Related notes
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-08-20-read-only-by-design-letting-ai-explore-your-database-without-the-risk-of-writes]]
- [[2026-10-15-why-my-database-client-makes-you-review-every-edit-before-it-runs]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]
- [[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]

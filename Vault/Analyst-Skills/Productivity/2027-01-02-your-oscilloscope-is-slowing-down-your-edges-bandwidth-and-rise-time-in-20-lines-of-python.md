---
title: 'Your Oscilloscope Is Slowing Down Your Edges: Bandwidth and Rise Time in 20
  Lines of Python'
date: '2027-01-02'
source: https://dev.to/ohmsavvy/your-oscilloscope-is-slowing-down-your-edges-bandwidth-and-rise-time-in-20-lines-of-python-68g
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#python'
related:
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-10-14-how-to-turn-google-maps-scraper-output-into-a-scored-local-seo-lead-list]]'
- '[[2026-12-06-stop-writing-ga4-bigquery-sql-by-hand-a-claude-code-workflow-that-drafts-dry-runs-and-fixes-queries]]'
- '[[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]'
- '[[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]'
- '[[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]'
status: unread
---

> **TL;DR:** If you have ever measured a clean, fast digital edge on a cheap scope and got a slower rise time than the datasheet promised, the scope may be the part you are actually measuring. A few lines of Python make it obvious ho…

## What’s new and why it matters
If you have ever measured a clean, fast digital edge on a cheap scope and got a slower rise time than the datasheet promised, the scope may be the part you are actually measuring. A few lines of Python make it obvious how much your instrument adds. The two rules of thumb 1. Rise time from bandwidth. For a scope with a roughly Gaussian (single-pole-like) frequency response, the 10–90 % rise time of the scope itself is about: t_rise ≈ 0.35 / BW So a 100 MHz scope has an intrinsic rise time of about 3.5 ns, a 50 MHz scope about 7 ns, and a 200 MHz scope about 1.75 ns. Scopes with a sharper (flatt…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ohmsavvy/your-oscilloscope-is-slowing-down-your-edges-bandwidth-and-rise-time-in-20-lines-of-python-68g

## Related notes
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-10-14-how-to-turn-google-maps-scraper-output-into-a-scored-local-seo-lead-list]]
- [[2026-12-06-stop-writing-ga4-bigquery-sql-by-hand-a-claude-code-workflow-that-drafts-dry-runs-and-fixes-queries]]
- [[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]
- [[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]
- [[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]

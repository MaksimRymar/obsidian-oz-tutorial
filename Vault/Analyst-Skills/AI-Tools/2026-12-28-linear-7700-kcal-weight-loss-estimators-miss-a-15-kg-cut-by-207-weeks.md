---
title: Linear 7,700 kcal Weight-Loss Estimators Miss a 15 kg Cut by 20.7 Weeks
date: '2026-12-28'
source: https://dev.to/tshelton_eng/linear-7700-kcal-weight-loss-estimators-miss-a-15-kg-cut-by-207-weeks-249g
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-19-the-t-table-i-actually-use-two-tailed-generated-with-scipy]]'
- '[[2026-10-12-espn-scores-scraper-a-game-that-has-not-started-still-shows-0-0]]'
- '[[2026-12-26-what-to-do-after-missing-study-days-six-re-planning-rules-compared-for-a-claude-and-osfoundry-study-plan]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
status: unread
---

> **TL;DR:** Calorie-tracking applications routinely forecast target dates by dividing planned weight loss by a constant daily energy deficit: weeks = (loss_kg * 7700) / (deficit_kcal * 7) . That straight-line formula omits physiolog…

## What’s new and why it matters
Calorie-tracking applications routinely forecast target dates by dividing planned weight loss by a constant daily energy deficit: weeks = (loss_kg * 7700) / (deficit_kcal * 7) . That straight-line formula omits physiological feedback. As body mass decreases, maintenance expenditure declines with it, converting a linear countdown into a first-order exponential decay ODE with a finite steady-state ceiling. Evaluating that static equation against the 22 kcal/kg resting-drop and 6% adaptive-thermogenesis parameters documented in the KiloCurve NIH dynamic metabolic adaptation guide quantifies both…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tshelton_eng/linear-7700-kcal-weight-loss-estimators-miss-a-15-kg-cut-by-207-weeks-249g

## Related notes
- [[2026-12-19-the-t-table-i-actually-use-two-tailed-generated-with-scipy]]
- [[2026-10-12-espn-scores-scraper-a-game-that-has-not-started-still-shows-0-0]]
- [[2026-12-26-what-to-do-after-missing-study-days-six-re-planning-rules-compared-for-a-claude-and-osfoundry-study-plan]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]

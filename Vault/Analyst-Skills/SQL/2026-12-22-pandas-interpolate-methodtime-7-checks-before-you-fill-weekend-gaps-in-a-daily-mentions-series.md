---
title: 'pandas interpolate method=''time'': 7 Checks Before You Fill Weekend Gaps
  in a Daily Mentions Series'
date: '2026-12-22'
source: https://dev.to/dustinliang/pandas-interpolate-methodtime-7-checks-before-you-fill-weekend-gaps-in-a-daily-mentions-series-53ck
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
status: unread
---

> **TL;DR:** Use interpolate(method='time') when a DatetimeIndex has uneven gaps; method='linear' ignores timestamps and treats rows as equally spaced. On a three-point simulated mentions log (pandas 3.0.6), Friday 15:00 = 80 and Mon…

## What’s new and why it matters
Use interpolate(method='time') when a DatetimeIndex has uneven gaps; method='linear' ignores timestamps and treats rows as equally spaced. On a three-point simulated mentions log (pandas 3.0.6), Friday 15:00 = 80 and Monday 09:30 = 20, with a Saturday 15:00 placeholder, linear filled Saturday at 50.00 while time filled it at 58.35 — that is 80 + (20−80)×(24/66.5), matching the official interpolate docs. Do not use it alone on a six-day hole: with limit=2, pandas still paints the first two NaNs and leaves the rest empty (documented in pandas issue 36352). The numbers below come from a simulated…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dustinliang/pandas-interpolate-methodtime-7-checks-before-you-fill-weekend-gaps-in-a-daily-mentions-series-53ck

## Related notes
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]

---
title: 'Quick tip: "updated today" doesn''t mean the data is from today'
date: '2027-01-02'
source: https://dev.to/hussain_a96/quick-tip-updated-today-doesnt-mean-the-data-is-from-today-41e8
domain: SQL
relevance: 🟡
tags:
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]'
- '[[2026-09-15-looking-for-a-multimarket-stock-api-pull-ashare-hong-kong-and-us-quotes-in-python]]'
- '[[2026-10-14-the-5-mistakes-i-made-as-a-beginner-data-analyst-and-how-to-fix-them]]'
- '[[2026-11-09-tracking-smm-order-status-in-bulk-a-cron-job-that-emails-you-only-when-something-breaks]]'
- '[[2026-11-01-spark-is-lazy-and-that-one-fact-explains-most-beginner-confusion]]'
status: unread
---

> **TL;DR:** Short one, and a bit of a holiday one. Calgary's building permit data says it was updated on New Year's Day. The newest permit in it is from December 30. Both are true. "Updated" means something in the rows changed. It d…

## What’s new and why it matters
Short one, and a bit of a holiday one. Calgary's building permit data says it was updated on New Year's Day. The newest permit in it is from December 30. Both are true. "Updated" means something in the rows changed. It doesn't mean new permits showed up. If you pull data after a long weekend and trust the date at the top of the page, you can think you're looking at everything up to today when you're actually a couple of days behind. The check Calgary and Edmonton both run their open data on Socrata, so you can ask for the newest date right in the URL. Paste this in your browser: https : //data…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/hussain_a96/quick-tip-updated-today-doesnt-mean-the-data-is-from-today-41e8

## Related notes
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]
- [[2026-09-15-looking-for-a-multimarket-stock-api-pull-ashare-hong-kong-and-us-quotes-in-python]]
- [[2026-10-14-the-5-mistakes-i-made-as-a-beginner-data-analyst-and-how-to-fix-them]]
- [[2026-11-09-tracking-smm-order-status-in-bulk-a-cron-job-that-emails-you-only-when-something-breaks]]
- [[2026-11-01-spark-is-lazy-and-that-one-fact-explains-most-beginner-confusion]]

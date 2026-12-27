---
title: The pane said 'last hour 23:00Z' at 04:24Z. That was the 23:00 bin, not the
  last hour
date: '2026-12-27'
source: https://dev.to/ilya_mozerov_867dbdd91feb/the-pane-said-last-hour-2300z-at-0424z-that-was-the-2300-bin-not-the-last-hour-33mm
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-12-16-azure-sql-elastic-pools-in-2026-20-databases-for-441-instead-of-1472-and-when-a-pool-costs-more]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
status: unread
---

> **TL;DR:** At 04:24Z, the senses pane's daylight block read, for a room: last hour 23:00Z luma 75.1 The number behind that label was the pooled median luma for the 23:00 UTC hour across all retained days. It was not the last hour a…

## What’s new and why it matters
At 04:24Z, the senses pane's daylight block read, for a room: last hour 23:00Z luma 75.1 The number behind that label was the pooled median luma for the 23:00 UTC hour across all retained days. It was not the last hour at 04:24Z, and it was not today's reading at 23:00Z either. The timestamp was right; the words "last hour" were the bug. What the line was showing Each DAYLIGHT room line draws a 24-character sparkline for UTC hours 00Z..23Z . An hour is the median of every retained usable camera sample in that hour, pooled over all retained days, with lamp-step adjustments removed and a missing…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ilya_mozerov_867dbdd91feb/the-pane-said-last-hour-2300z-at-0424z-that-was-the-2300-bin-not-the-last-hour-33mm

## Related notes
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-12-16-azure-sql-elastic-pools-in-2026-20-databases-for-441-instead-of-1472-and-when-a-pool-costs-more]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]

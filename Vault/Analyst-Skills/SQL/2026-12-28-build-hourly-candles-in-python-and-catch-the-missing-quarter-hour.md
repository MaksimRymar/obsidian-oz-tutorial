---
title: Build hourly candles in Python and catch the missing quarter hour
date: '2026-12-28'
source: https://dev.to/sidechair/build-hourly-candles-in-python-and-catch-the-missing-quarter-hour-4i01
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-12-25-the-left-join-check-passed-why-does-the-csv-have-two-extra-rows]]'
- '[[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]'
- '[[2026-12-22-16-python-traps-that-catch-even-senior-developers]]'
- '[[2026-11-17-debugging-sql-should-be-just-like-debugging-code]]'
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
status: unread
---

> **TL;DR:** A file starts at 00:45. You grab four rows, take the first open and last close, and label the result 01:00. Every price in that candle came from the file. The high even looks right. The low is wrong by 29.37. It came fro…

## What’s new and why it matters
A file starts at 00:45. You grab four rows, take the first open and last close, and label the result 01:00. Every price in that candle came from the file. The high even looks right. The low is wrong by 29.37. It came from the 00:45 row. Here's a small Python exercise you can run before trusting a resampled chart. You'll need a text editor and Python 3. The sample fits in the script. Draw the hour first Take five consecutive BTC observations from November 3, 2026. Each timestamp marks the beginning of a fifteen minute interval. We'll work in UTC and name each hour by its start. Start Open High…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/sidechair/build-hourly-candles-in-python-and-catch-the-missing-quarter-hour-4i01

## Related notes
- [[2026-12-25-the-left-join-check-passed-why-does-the-csv-have-two-extra-rows]]
- [[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]
- [[2026-12-22-16-python-traps-that-catch-even-senior-developers]]
- [[2026-11-17-debugging-sql-should-be-just-like-debugging-code]]
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]

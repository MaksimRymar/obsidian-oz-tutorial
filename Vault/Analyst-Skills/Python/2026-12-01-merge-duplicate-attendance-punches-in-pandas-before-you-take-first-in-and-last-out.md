---
title: Merge duplicate attendance punches in pandas before you take first in and last
  out
date: '2026-12-01'
source: https://dev.to/murabyte_tools/merge-duplicate-attendance-punches-in-pandas-before-you-take-first-in-and-last-out-2ja2
domain: Python
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-25-the-4-excel-jobs-i-refuse-to-do-by-hand-anymore-so-i-automated-them-in-python]]'
- '[[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]'
- '[[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]'
- '[[2026-11-13-reverse-engineer-the-shadow-spreadsheet-turn-the-excel-your-team-still-uses-after-go-live-into-a-backlog]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
- '[[2026-11-04-reading-medium-articles-by-tag-author-and-publication-with-rss-and-where-it-stops]]'
status: unread
---

> **TL;DR:** Disclosure: I make PunchSheet at Murabyte, which is mentioned at the end. Written with AI assistance and reviewed by Murabyte. Attendance devices often log the same tap twice within a few seconds. If you take "first punc…

## What’s new and why it matters
Disclosure: I make PunchSheet at Murabyte, which is mentioned at the end. Written with AI assistance and reviewed by Murabyte. Attendance devices often log the same tap twice within a few seconds. If you take "first punch in, last punch out" without cleaning those, one extra row can hide a real check-out. Here is a small pandas routine that merges near-duplicate punches first. The input One row per punch: employee ID and a timestamp. import pandas as pd df = pd . read_csv ( "punches.csv" , parse_dates = [ "timestamp" ] ) df = df . sort_values ( [ "employee_id" , "timestamp" ] ) . reset_index (…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/murabyte_tools/merge-duplicate-attendance-punches-in-pandas-before-you-take-first-in-and-last-out-2ja2

## Related notes
- [[2026-09-25-the-4-excel-jobs-i-refuse-to-do-by-hand-anymore-so-i-automated-them-in-python]]
- [[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]
- [[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]
- [[2026-11-13-reverse-engineer-the-shadow-spreadsheet-turn-the-excel-your-team-still-uses-after-go-live-into-a-backlog]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
- [[2026-11-04-reading-medium-articles-by-tag-author-and-publication-with-rss-and-where-it-stops]]

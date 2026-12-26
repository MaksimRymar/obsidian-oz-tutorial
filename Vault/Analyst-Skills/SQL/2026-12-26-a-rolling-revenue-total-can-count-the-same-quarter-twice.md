---
title: A Rolling Revenue Total Can Count the Same Quarter Twice
date: '2026-12-26'
source: https://dev.to/eqvero/a-rolling-revenue-total-can-count-the-same-quarter-twice-2ibk
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-23-count-every-late-annual-report-in-a-year-with-python-and-the-secs-free-index]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-06-20-sql-pattern-series-7-the-running-total-pattern]]'
- '[[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]'
status: unread
---

> **TL;DR:** A rolling four-quarter revenue chart can jump after a filing even when the company reports no sudden change in the business. The pipeline may have added a nine-month year-to-date figure to the first two quarters a second…

## What’s new and why it matters
A rolling four-quarter revenue chart can jump after a filing even when the company reports no sudden change in the business. The pipeline may have added a nine-month year-to-date figure to the first two quarters a second time. Consider an invented company with a December year-end. Its filing reports revenue of $100 million for the first three months, $230 million for the first six months, and $390 million for the first nine months. These are cumulative duration facts. Summing them gives $720 million, although the reported nine-month revenue is $390 million. The derived second and third quarter…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/eqvero/a-rolling-revenue-total-can-count-the-same-quarter-twice-2ibk

## Related notes
- [[2026-12-23-count-every-late-annual-report-in-a-year-with-python-and-the-secs-free-index]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-06-20-sql-pattern-series-7-the-running-total-pattern]]
- [[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]

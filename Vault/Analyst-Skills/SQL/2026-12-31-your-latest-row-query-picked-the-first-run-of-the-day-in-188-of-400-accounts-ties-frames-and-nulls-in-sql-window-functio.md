---
title: 'Your Latest-Row Query Picked the First Run of the Day in 188 of 400 Accounts:
  Ties, Frames, and NULLs in SQL Window Functions'
date: '2026-12-31'
source: https://dev.to/yuya_ai_lab/your-latest-row-query-picked-the-first-run-of-the-day-in-188-of-400-accounts-ties-frames-and-gl5
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** A window function looks like another column you can select. It is really three decisions you did not write down: which row wins a tie, which rows the frame includes, and where NULLs sort. I wrote six ordinary reporting q…

## What’s new and why it matters
A window function looks like another column you can select. It is really three decisions you did not write down: which row wins a tie, which rows the frame includes, and where NULLs sort. I wrote six ordinary reporting queries against a synthetic billing ledger — 400 accounts, 12,631 runs, 30 days — and checked every answer against a Python oracle. None raised an error. All six returned a plausible number. "Latest run per account" was wrong for 188 of 400 accounts ( 47.00% ): with ROW_NUMBER() OVER (PARTITION BY account_id ORDER BY day_num DESC) rank 1 went to the first run of the last day in…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yuya_ai_lab/your-latest-row-query-picked-the-first-run-of-the-day-in-188-of-400-accounts-ties-frames-and-gl5

## Related notes
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]

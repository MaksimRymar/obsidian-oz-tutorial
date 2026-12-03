---
title: 'date_part and extract in GBase 8a: Every Type and Its Result'
date: '2026-12-03'
source: https://dev.to/michaelfv/datepart-and-extract-in-gbase-8a-every-type-and-its-result-4fo9
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-08-04-you-cant-unit-test-an-llm-heres-what-i-built-instead]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-03-11-sql-joins-window-functions]]'
status: unread
---

> **TL;DR:** GBase 8a provides date_part to extract parts of a date, plus an Oracle-compatible extract . This post covers both functions in the China-domestically developed GBase 8a MPP database from GBASE, with the complete set of t…

## What’s new and why it matters
GBase 8a provides date_part to extract parts of a date, plus an Oracle-compatible extract . This post covers both functions in the China-domestically developed GBase 8a MPP database from GBASE, with the complete set of type values from the source examples. Reference The companion note on the date_trunc date-truncation function. Syntax date_part ( type , date ) extract ( type from date ) type is the part to extract. milliseconds returns a decimal; every other type returns bigint(12) . date is normally a datetime; a date value is converted to datetime automatically. date_part accepts the type bo…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/datepart-and-extract-in-gbase-8a-every-type-and-its-result-4fo9

## Related notes
- [[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-08-04-you-cant-unit-test-an-llm-heres-what-i-built-instead]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-03-11-sql-joins-window-functions]]

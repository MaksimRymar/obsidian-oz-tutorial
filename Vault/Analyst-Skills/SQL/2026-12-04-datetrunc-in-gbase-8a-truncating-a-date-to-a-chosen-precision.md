---
title: 'date_trunc in GBase 8a: Truncating a Date to a Chosen Precision'
date: '2026-12-04'
source: https://dev.to/michaelfv/datetrunc-in-gbase-8a-truncating-a-date-to-a-chosen-precision-2a0i
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-03-datepart-and-extract-in-gbase-8a-every-type-and-its-result]]'
- '[[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]'
- '[[2026-11-29-using-ntile-in-gbase-8a-splitting-rows-into-ranked-buckets]]'
- '[[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-10-09-x-x---1-and-three-other-bit-tricks-and-the-one-that-lies-about-negative-numbers]]'
status: unread
---

> **TL;DR:** date_trunc cuts off every part of a date below a given precision. This post walks through all supported type values for the China-domestically developed GBase 8a MPP database from GBASE, with the original output of each…

## What’s new and why it matters
date_trunc cuts off every part of a date below a given precision. This post walks through all supported type values for the China-domestically developed GBase 8a MPP database from GBASE, with the original output of each example. Reference The companion note on the date_part and extract date functions. Syntax date_trunc ( type , date ) type : the precision position to truncate at; everything below it is cut off. date : normally a datetime; a date value is converted to datetime automatically. type accepts both the quoted and unquoted forms, for example year and 'year' . The examples below do not…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/michaelfv/datetrunc-in-gbase-8a-truncating-a-date-to-a-chosen-precision-2a0i

## Related notes
- [[2026-12-03-datepart-and-extract-in-gbase-8a-every-type-and-its-result]]
- [[2026-08-30-sql-date-functions-how-to-group-by-month-without-losing-one]]
- [[2026-11-29-using-ntile-in-gbase-8a-splitting-rows-into-ranked-buckets]]
- [[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-10-09-x-x---1-and-three-other-bit-tricks-and-the-one-that-lies-about-negative-numbers]]

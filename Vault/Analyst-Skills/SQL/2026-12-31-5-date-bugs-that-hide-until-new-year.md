---
title: 5 date bugs that hide until New Year
date: '2026-12-31'
source: https://dev.to/spran1/5-date-bugs-that-hide-until-new-year-10jb
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-10-13-snowflake-sql-patterns-for-revenue-reporting]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-29-your-weekly-report-may-break-this-friday-the-year-and-the-iso-week-disagree]]'
status: unread
---

> **TL;DR:** Date code can pass every test in June and still be wrong on December 31. The input that breaks it only exists for a few days a year. Here are five to check before the clock rolls over, using 2026 into 2027, when the cale…

## What’s new and why it matters
Date code can pass every test in June and still be wrong on December 31. The input that breaks it only exists for a few days a year. Here are five to check before the clock rolls over, using 2026 into 2027, when the calendar is unusually unkind. December 31, 2026 is a Thursday, January 1 is a Friday, and the week they share belongs to the old year. The examples use Java, Python and Postgres, but the same questions apply to any stack that formats dates or totals things by year. 1. YYYY is not the same as yyyy In Java's DateTimeFormatter , yyyy is the calendar year (strictly, year of era) and Y…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/spran1/5-date-bugs-that-hide-until-new-year-10jb

## Related notes
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-10-13-snowflake-sql-patterns-for-revenue-reporting]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-29-your-weekly-report-may-break-this-friday-the-year-and-the-iso-week-disagree]]

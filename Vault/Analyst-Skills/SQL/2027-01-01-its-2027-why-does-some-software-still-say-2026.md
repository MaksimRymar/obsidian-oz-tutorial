---
title: It's 2027. Why Does Some Software Still Say 2026?
date: '2027-01-01'
source: https://dev.to/archstack/its-2027-why-does-some-software-still-say-2026-2efc
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-31-5-date-bugs-that-hide-until-new-year]]'
- '[[2026-12-29-your-weekly-report-may-break-this-friday-the-year-and-the-iso-week-disagree]]'
- '[[2026-08-21-comment-on-table-how-to-store-a-table-description-in-the-database-itself]]'
- '[[2026-12-29-date-dimension-table-design-for-iso-week-reporting]]'
- '[[2026-11-14-pricing-rental-car-excess-as-a-tiny-data-problem-with-real-tasmanian-numbers]]'
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
status: unread
---

> **TL;DR:** Happy New Year! Ask your database which week today is, and it may say 2026, week 53 . It isn't broken. It's answering a different question. Who owns a week that crosses New Year? This week runs from Monday, December 28,…

## What’s new and why it matters
Happy New Year! Ask your database which week today is, and it may say 2026, week 53 . It isn't broken. It's answering a different question. Who owns a week that crosses New Year? This week runs from Monday, December 28, 2026 to Sunday, January 3, 2027. Four days fall in 2026 and three in 2027. Under ISO 8601, weeks start on Monday and a week is never split between two years. It belongs to the year that holds most of its days. So all seven days, today included, are in week 53 of 2026. Week 1 of 2027 starts on Monday, January 4. The year that owns the week is called the week year (also week-base…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/archstack/its-2027-why-does-some-software-still-say-2026-2efc

## Related notes
- [[2026-12-31-5-date-bugs-that-hide-until-new-year]]
- [[2026-12-29-your-weekly-report-may-break-this-friday-the-year-and-the-iso-week-disagree]]
- [[2026-08-21-comment-on-table-how-to-store-a-table-description-in-the-database-itself]]
- [[2026-12-29-date-dimension-table-design-for-iso-week-reporting]]
- [[2026-11-14-pricing-rental-car-excess-as-a-tiny-data-problem-with-real-tasmanian-numbers]]
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]

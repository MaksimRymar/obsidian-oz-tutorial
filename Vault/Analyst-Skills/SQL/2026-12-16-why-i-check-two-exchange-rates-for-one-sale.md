---
title: Why I check two exchange rates for one sale
date: '2026-12-16'
source: https://dev.to/akarazhev/why-i-check-two-exchange-rates-for-one-sale-24p9
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-07-18-im-not-a-real-developer-so-i-built-my-app-the-simplest-way-possible]]'
- '[[2026-10-29-two-requests-one-rule-two-rows-fixing-the-insert-where-not-exists-race-in-postgresql]]'
- '[[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
- '[[2026-11-11-how-a-left-join-lost-a-1000-invoice-at-month-end]]'
- '[[2026-12-04-claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box]]'
status: unread
---

> **TL;DR:** A customer paid $122.40. The payment processor recorded €100 and the shop recorded €102. Would you leave the €2 difference open at month-end? In this demo , you can change the date the shop booked the sale. The amounts s…

## What’s new and why it matters
A customer paid $122.40. The payment processor recorded €100 and the shop recorded €102. Would you leave the €2 difference open at month-end? In this demo , you can change the date the shop booked the sale. The amounts stay fixed. On one date, both entries make sense. For another, I tried copying the previous day's rate into a gap in the data. That gave me an exact match too. Why I needed a new example In my first Stripe demo , two sales were off by €1.26 and €2.91. I tried booking both a day later. Neither difference moved. Furqan Ashraf spotted the problem . I'd used one rate for all of Sept…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/akarazhev/why-i-check-two-exchange-rates-for-one-sale-24p9

## Related notes
- [[2026-07-18-im-not-a-real-developer-so-i-built-my-app-the-simplest-way-possible]]
- [[2026-10-29-two-requests-one-rule-two-rows-fixing-the-insert-where-not-exists-race-in-postgresql]]
- [[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
- [[2026-11-11-how-a-left-join-lost-a-1000-invoice-at-month-end]]
- [[2026-12-04-claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box]]

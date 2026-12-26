---
title: 'One backtest, two max drawdowns: 11% or 28%?'
date: '2026-12-26'
source: https://dev.to/sidechair/one-backtest-two-max-drawdowns-11-or-28-54p1
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
- '[[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]'
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
- '[[2026-10-07-a-website-shared-by-more-than-three-places-is-a-chain-and-163-of-the-318-we-flagged-had-no-brand-field]]'
- '[[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]'
- '[[2026-08-21-which-sql-database-should-you-install]]'
status: unread
---

> **TL;DR:** A 12-month momentum rule on QQQ daily bars has a max drawdown of about 11%. It also has a max drawdown of about 28%. Both come from one run of our own Python re-implementation of the backtest. Same bars, same trades. Wha…

## What’s new and why it matters
A 12-month momentum rule on QQQ daily bars has a max drawdown of about 11%. It also has a max drawdown of about 28%. Both come from one run of our own Python re-implementation of the backtest. Same bars, same trades. What changes is the definition. Two max drawdowns TradingView documents two of them. Max drawdown (intrabar) measures from Max Equity before the trade opened. That peak comes from initial capital and the equity of trades that are already closed. While a long position is open, the drawdown is: Max_Equity - Equity_on_Entry + Numbers_of_Contracts * (Entry_Price - Current_Low) Max dra…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/sidechair/one-backtest-two-max-drawdowns-11-or-28-54p1

## Related notes
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
- [[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]
- [[2026-10-07-a-website-shared-by-more-than-three-places-is-a-chain-and-163-of-the-318-we-flagged-had-no-brand-field]]
- [[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]
- [[2026-08-21-which-sql-database-should-you-install]]

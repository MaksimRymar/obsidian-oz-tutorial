---
title: Build a dividend stock screener in Python
date: '2026-12-02'
source: https://dev.to/louis_terrell_dev/build-a-dividend-stock-screener-in-python-1g4i
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tutorial'
related:
- '[[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]'
- '[[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-23-one-real-scan-counts-a-hundred-ranking-a-curation-queue-by-your-own-users]]'
status: unread
---

> **TL;DR:** Originally published on the apiwren API guides . In this tutorial you will build a dividend screener. It reads 20 stocks in one request and keeps those with a dividend yield of at least 2.5% and a payout ratio of at most…

## What’s new and why it matters
Originally published on the apiwren API guides . In this tutorial you will build a dividend screener. It reads 20 stocks in one request and keeps those with a dividend yield of at least 2.5% and a payout ratio of at most 80%. For each one it prints yield, payout ratio, P/E, price and the ex-dividend date. It uses Yahoo Finance Turbo and about 50 lines of Python. Not investment advice. What you need: Python 3.8+, pip install requests , and a free RapidAPI key. 1. Subscribe to the free plan Open the Yahoo Finance Turbo on RapidAPI and subscribe to the free Basic plan (20 requests a month). Copy…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/louis_terrell_dev/build-a-dividend-stock-screener-in-python-1g4i

## Related notes
- [[2026-10-28-look-up-a-companys-lei-sec-filings-and-revenue-with-python-gleif-sec-edgar-no-api-key]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-11-27-how-to-pull-agoda-hotel-prices-into-python-with-an-apify-actor]]
- [[2026-11-03-find-duplicate-rows-in-a-csv-by-key-column-with-python-no-pandas]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-23-one-real-scan-counts-a-hundred-ranking-a-curation-queue-by-your-own-users]]

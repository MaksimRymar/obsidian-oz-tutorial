---
title: 22 of 23 public records did not pass; 1 did (16 December 2026)
date: '2026-12-16'
source: https://dev.to/qarbeq/22-of-23-public-records-did-not-pass-1-did-16-december-2026-1ika
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-24-our-two-state-ucc-run-returned-200-rows-127-filings-and-zero-from-colorado]]'
- '[[2026-08-07-i-paged-a-table-with-no-order-by-and-lost-2797-rows]]'
- '[[2026-04-24-the-five-most-important-columns-to-add-to-every-database-table]]'
- '[[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]'
status: unread
---

> **TL;DR:** We put 23 public crypto trading records through the same inspection. 1 passed; 22 did not. Where the data comes from Hyperliquid's public API (api.hyperliquid.xyz): the live stream of BTC trades, and for each wallet it s…

## What’s new and why it matters
We put 23 public crypto trading records through the same inspection. 1 passed; 22 did not. Where the data comes from Hyperliquid's public API (api.hyperliquid.xyz): the live stream of BTC trades, and for each wallet it showed, that wallet's own public fills and funding payments. No account, key or purchase is involved, and no address is kept. What we did A ten-minute window of the public BTC trades stream on Hyperliquid gave us 25 distinct addresses, in order of appearance. No leaderboard. For each we fetched 180 days of fills and funding payments, both public. 2 had fewer than 50 fills and we…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/qarbeq/22-of-23-public-records-did-not-pass-1-did-16-december-2026-1ika

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-24-our-two-state-ucc-run-returned-200-rows-127-filings-and-zero-from-colorado]]
- [[2026-08-07-i-paged-a-table-with-no-order-by-and-lost-2797-rows]]
- [[2026-04-24-the-five-most-important-columns-to-add-to-every-database-table]]
- [[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]

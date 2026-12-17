---
title: 'A withdrawal is not a buy: classifying whale moves from transfer logs'
date: '2026-12-17'
source: https://dev.to/deepbluealpha/a-withdrawal-is-not-a-buy-classifying-whale-moves-from-transfer-logs-4pjh
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
- '[[2026-08-05-reconstructing-wallet-journeys-across-dex-frontends-one-chain-at-a-time]]'
- '[[2026-10-09-dont-let-a-new-signal-engine-write-fake-trades-a-warm-up-flag-for-trading-alert-bots]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** If you build anything on top of ERC-20 transfer logs, sooner or later you have to answer a question that sounds trivial: did this wallet buy the token, or did it just move it? This post walks through how we answer that a…

## What’s new and why it matters
If you build anything on top of ERC-20 transfer logs, sooner or later you have to answer a question that sounds trivial: did this wallet buy the token, or did it just move it? This post walks through how we answer that at Deep Blue Alpha, a tracker for large Ethereum wallets ( https://deepbluealpha.io ). The labelling error A transfer log tells you that tokens moved from address A to address B. It does not tell you why. Two very different events produce a wallet's balance going up: The wallet swapped something for the token on a DEX. A coin changed hands at a price. That is a buy. The wallet w…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/deepbluealpha/a-withdrawal-is-not-a-buy-classifying-whale-moves-from-transfer-logs-4pjh

## Related notes
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
- [[2026-08-05-reconstructing-wallet-journeys-across-dex-frontends-one-chain-at-a-time]]
- [[2026-10-09-dont-let-a-new-signal-engine-write-fake-trades-a-warm-up-flag-for-trading-alert-bots]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

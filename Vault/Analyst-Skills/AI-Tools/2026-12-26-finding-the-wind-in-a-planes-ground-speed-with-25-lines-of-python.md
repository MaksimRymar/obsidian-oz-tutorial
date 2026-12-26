---
title: Finding the wind in a plane's ground speed with 25 lines of Python
date: '2026-12-26'
source: https://dev.to/logicencoder/finding-the-wind-in-a-planes-ground-speed-with-25-lines-of-python-315a
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#tool'
related:
- '[[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-12-23-intersystems-iris-tips-and-tricks-for-beginners---what-the-sqlcode-tells-you-before-you-read-the-message]]'
- '[[2026-11-23-chunking-for-rag-without-losing-the-page-number-per-page-chunks-in-postgresql]]'
- '[[2026-09-07-like-in-sql-explained-for-beginners]]'
- '[[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]'
status: unread
---

> **TL;DR:** On 10 December 2026 an RAF tanker flew an oval over the North Sea for 3 hours and 38 minutes. Our flight tracker logged 67 reports from it: time, position, height, ground speed, track. Nothing about wind. The wind is in…

## What’s new and why it matters
On 10 December 2026 an RAF tanker flew an oval over the North Sea for 3 hours and 38 minutes. Our flight tracker logged 67 reports from it: time, position, height, ground speed, track. Nothing about wind. The wind is in there anyway. About 25 lines of Python find it: 97 km/h from 284° . The weather archive for that place, height and time says 88 to 108 km/h from 288 to 296°. This post is for anyone who likes getting one more number out of data they already have. You get the idea, code that runs, and the ways it can fool you. Where does the wind hide? A plane moves through the air at its airspe…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/logicencoder/finding-the-wind-in-a-planes-ground-speed-with-25-lines-of-python-315a

## Related notes
- [[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-12-23-intersystems-iris-tips-and-tricks-for-beginners---what-the-sqlcode-tells-you-before-you-read-the-message]]
- [[2026-11-23-chunking-for-rag-without-losing-the-page-number-per-page-chunks-in-postgresql]]
- [[2026-09-07-like-in-sql-explained-for-beginners]]
- [[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]

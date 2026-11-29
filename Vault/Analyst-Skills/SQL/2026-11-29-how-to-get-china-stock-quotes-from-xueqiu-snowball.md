---
title: How to Get China Stock Quotes from Xueqiu (Snowball)
date: '2026-11-29'
source: https://dev.to/loserrrrrrrrrrrc/how-to-get-china-stock-quotes-from-xueqiu-snowball-2ghg
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]'
- '[[2026-11-05-224-new-remote-jobs-in-twelve-days-thirty-one-were-posted-in-the-last-24-hours]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-11-16-oracle-fusion-rest-api-returns-only-25-invoices-page-through-with-limit-offset-and-hasmore]]'
- '[[2026-10-07-when-my-house-price-model-hit-100-accuracy-i-should-have-been-worried]]'
- '[[2026-10-10-your-ebay-sold-price-data-is-149-too-high-and-the-response-looks-fine]]'
status: unread
---

> **TL;DR:** When the xq_a_token cookie expires, Xueqiu does not return an error. It returns an empty array. HTTP 200. error_code: 0 . data present but hollow. Your loop iterates zero times, writes zero rows, exits cleanly, and your…

## What’s new and why it matters
When the xq_a_token cookie expires, Xueqiu does not return an error. It returns an empty array. HTTP 200. error_code: 0 . data present but hollow. Your loop iterates zero times, writes zero rows, exits cleanly, and your monitoring reports a successful run with no items — which is the same green check you get on a good day. I have had that state persist for six days on a job nobody was watching, and the only reason I caught it was that a chart went flat. The cold-start failure is a different shape, and knowing both saves time. A request with no cookie at all comes back 400 with an empty body. N…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/loserrrrrrrrrrrc/how-to-get-china-stock-quotes-from-xueqiu-snowball-2ghg

## Related notes
- [[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]
- [[2026-11-05-224-new-remote-jobs-in-twelve-days-thirty-one-were-posted-in-the-last-24-hours]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-11-16-oracle-fusion-rest-api-returns-only-25-invoices-page-through-with-limit-offset-and-hasmore]]
- [[2026-10-07-when-my-house-price-model-hit-100-accuracy-i-should-have-been-worried]]
- [[2026-10-10-your-ebay-sold-price-data-is-149-too-high-and-the-response-looks-fine]]

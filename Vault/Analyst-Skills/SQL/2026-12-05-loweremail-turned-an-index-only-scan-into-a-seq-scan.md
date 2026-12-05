---
title: lower(email) Turned an Index Only Scan Into a Seq Scan
date: '2026-12-05'
source: https://medium.com/@mizcausevic/lower-email-turned-an-index-only-scan-into-a-seq-scan-d7260453ab47?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-09-27-how-database-indexes-work-a-billion-rows-in-19-ms]]'
- '[[2026-11-25-every-name-checks-out-the-total-is-still-wrong]]'
- '[[2026-08-25-the-text-to-sql-accuracy-cliff-91-to-21-on-real-data]]'
- '[[2026-11-16-pulling-order-details-from-customer-emails-with-claude-the-not-stated-rule-explained]]'
- '[[2026-09-11-i-thought-duckdbs-variant-would-be-slow-then-i-tested-3-million-rows]]'
- '[[2026-11-07-using-claude-to-add-postgres-indexes-4-reasons-postgres-ignores-your-index-tested-on-1-million]]'
status: unread
---

> **TL;DR:** The same count went from 0.09 ms to 41.19 ms because the predicate wrapped the indexed column in a function. Continue reading on Medium »

## What’s new and why it matters
The same count went from 0.09 ms to 41.19 ms because the predicate wrapped the indexed column in a function. Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@mizcausevic/lower-email-turned-an-index-only-scan-into-a-seq-scan-d7260453ab47?source=rss------sql-5

## Related notes
- [[2026-09-27-how-database-indexes-work-a-billion-rows-in-19-ms]]
- [[2026-11-25-every-name-checks-out-the-total-is-still-wrong]]
- [[2026-08-25-the-text-to-sql-accuracy-cliff-91-to-21-on-real-data]]
- [[2026-11-16-pulling-order-details-from-customer-emails-with-claude-the-not-stated-rule-explained]]
- [[2026-09-11-i-thought-duckdbs-variant-would-be-slow-then-i-tested-3-million-rows]]
- [[2026-11-07-using-claude-to-add-postgres-indexes-4-reasons-postgres-ignores-your-index-tested-on-1-million]]

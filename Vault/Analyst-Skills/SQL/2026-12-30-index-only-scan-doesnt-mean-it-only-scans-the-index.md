---
title: Index Only Scan Doesn't Mean It Only Scans the Index.
date: '2026-12-30'
source: https://elpic.medium.com/index-only-scan-doesnt-mean-it-only-scans-the-index-2a139cbca252?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-12-05-loweremail-turned-an-index-only-scan-into-a-seq-scan]]'
- '[[2026-12-23-how-do-i-find-rows-that-have-any-of-these-tags-in-postgres]]'
- '[[2026-09-02-you-added-the-index-the-query-is-still-slow]]'
- '[[2026-08-23-you-added-an-index-your-query-is-still-slow-heres-why]]'
- '[[2026-07-19-but-i-added-an-index-why-is-my-sql-query-still-slow]]'
- '[[2026-07-07-your-postgresql-is-an-f1-car-stop-driving-in-first-gear-part-3]]'
status: unread
---

> **TL;DR:** A VACUUM took the query from 70 ms to 15 ms. A 10 percent update took it to 145 ms, and EXPLAIN still called it an index-only scan. Continue reading on Medium »

## What’s new and why it matters
A VACUUM took the query from 70 ms to 15 ms. A 10 percent update took it to 145 ms, and EXPLAIN still called it an index-only scan. Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://elpic.medium.com/index-only-scan-doesnt-mean-it-only-scans-the-index-2a139cbca252?source=rss------sql-5

## Related notes
- [[2026-12-05-loweremail-turned-an-index-only-scan-into-a-seq-scan]]
- [[2026-12-23-how-do-i-find-rows-that-have-any-of-these-tags-in-postgres]]
- [[2026-09-02-you-added-the-index-the-query-is-still-slow]]
- [[2026-08-23-you-added-an-index-your-query-is-still-slow-heres-why]]
- [[2026-07-19-but-i-added-an-index-why-is-my-sql-query-still-slow]]
- [[2026-07-07-your-postgresql-is-an-f1-car-stop-driving-in-first-gear-part-3]]

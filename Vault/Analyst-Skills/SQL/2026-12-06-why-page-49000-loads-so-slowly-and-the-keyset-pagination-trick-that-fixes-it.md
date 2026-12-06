---
title: Why Page 49,000 Loads So Slowly (and the Keyset Pagination Trick That Fixes
  It)
date: '2026-12-06'
source: https://sahilkhaire.medium.com/why-page-49-000-loads-so-slowly-and-the-keyset-pagination-trick-that-fixes-it-eac8246d410b?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-11-30-why-page-49000-is-so-slow-offset-vs-cursor-pagination-explained]]'
- '[[2026-11-09-why-page-10000-is-slow-offset-vs-keyset-pagination-in-php]]'
- '[[2026-11-30-page-1-is-instant-page-5000-times-out-offset-vs-keyset-pagination]]'
- '[[2026-11-23-stop-using-offset-for-pagination-it-is-killing-your-api-at-page-500]]'
- '[[2026-07-11-sql-pagination-done-right-offset-fetch-limit-keyset-cursors]]'
- '[[2026-05-29-part-11-indexes-and-performance]]'
status: unread
---

> **TL;DR:** OFFSET makes your database walk past every row you skip. Here’s the “remember where you stopped” approach I tested on a million rows. Continue reading on Medium »

## What’s new and why it matters
OFFSET makes your database walk past every row you skip. Here’s the “remember where you stopped” approach I tested on a million rows. Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://sahilkhaire.medium.com/why-page-49-000-loads-so-slowly-and-the-keyset-pagination-trick-that-fixes-it-eac8246d410b?source=rss------sql-5

## Related notes
- [[2026-11-30-why-page-49000-is-so-slow-offset-vs-cursor-pagination-explained]]
- [[2026-11-09-why-page-10000-is-slow-offset-vs-keyset-pagination-in-php]]
- [[2026-11-30-page-1-is-instant-page-5000-times-out-offset-vs-keyset-pagination]]
- [[2026-11-23-stop-using-offset-for-pagination-it-is-killing-your-api-at-page-500]]
- [[2026-07-11-sql-pagination-done-right-offset-fetch-limit-keyset-cursors]]
- [[2026-05-29-part-11-indexes-and-performance]]

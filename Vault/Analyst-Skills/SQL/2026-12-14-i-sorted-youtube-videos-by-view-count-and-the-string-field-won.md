---
title: I sorted YouTube videos by view count and the string field won
date: '2026-12-14'
source: https://dev.to/petix_pleasure_2bbaae7ce9/i-sorted-youtube-videos-by-view-count-and-the-string-field-won-4e22
domain: SQL
relevance: 🟡
tags:
- '#library'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-10-26-building-a-reliable-python-client-for-an-async-api]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
status: unread
---

> **TL;DR:** The panel showed five tutorials per topic, ranked by views, rebuilt every Monday. For three weeks it was right in the way a stopped clock is right. The topics I spot checked were popular ones, the numbers there were long…

## What’s new and why it matters
The panel showed five tutorials per topic, ranked by views, rebuilt every Monday. For three weeks it was right in the way a stopped clock is right. The topics I spot checked were popular ones, the numbers there were long and evenly spread, and the biggest one sat on top. Then a niche query broke it, and the video with three hundred thousand views was ranked above the video with one and a half million. The endpoint was not the problem. POST /youtube/search takes a query and a market, costs 1 credit, and returns a normal envelope. What was wrong was a four character decision I made while typing…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/petix_pleasure_2bbaae7ce9/i-sorted-youtube-videos-by-view-count-and-the-string-field-won-4e22

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-10-26-building-a-reliable-python-client-for-an-async-api]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]

---
title: Fetch every YouTube comment reply in Python
date: '2026-12-05'
source: https://dev.to/everyinfrahq/fetch-every-youtube-comment-reply-in-python-2a4k
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
status: unread
---

> **TL;DR:** When the YouTube comments API is missing replies, the usual cause is simple: the code reads only the first tier. A comment thread carries only some of its replies. Each top-level comment has its own reply list, and that…

## What’s new and why it matters
When the YouTube comments API is missing replies, the usual cause is simple: the code reads only the first tier. A comment thread carries only some of its replies. Each top-level comment has its own reply list, and that list has its own pages. On November 11, 2026, from 00:15 to 01:10 Singapore time (SGT), we sent 47 live requests to the EveryInfra youtube/comments endpoint for 4 public videos. Parent comments with more than 10 replies usually stopped at exactly 10 replies (38 of 83 cases). One popular comment declared 588 replies, and the same response carried none of them. With newest sort,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/everyinfrahq/fetch-every-youtube-comment-reply-in-python-2a4k

## Related notes
- [[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]

---
title: 'Schedule Posts Exactly Once in Python: Claim Due Posts With a SQLite Lease
  So Two Workers Never Double-Publish'
date: '2026-12-28'
source: https://dev.to/danidiemzy/schedule-posts-exactly-once-in-python-claim-due-posts-with-a-sqlite-lease-so-two-workers-never-4e02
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
- '[[2026-09-30-a-select-that-returned-more-rows-than-its-limit]]'
- '[[2026-12-16-pay-out-exactly-once-a-conditional-update-as-a-lock-on-cloudflare-d1]]'
- '[[2026-12-05-putting-a-time-limit-on-batch-writes-in-a-plsql-api]]'
- '[[2026-09-19-the-postgres-job-claim-query-that-silently-claims-the-same-job-twice]]'
- '[[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]'
- '[[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]'
status: unread
---

> **TL;DR:** The most embarrassing bug a social media scheduler can have is not a missed post. It is the same post going out twice, three minutes apart, on a client's LinkedIn page. When I started running more than one worker to sche…

## What’s new and why it matters
The most embarrassing bug a social media scheduler can have is not a missed post. It is the same post going out twice, three minutes apart, on a client's LinkedIn page. When I started running more than one worker to schedule posts for a few dozen accounts, that is exactly what happened: two processes woke up on the same tick, both saw a post that was due, and both published it. This article walks through the fix I settled on: a small SQLite queue where a worker has to claim a post with a time-limited lease before it is allowed to publish. It is about 45 lines of standard-library Python, it sur…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/danidiemzy/schedule-posts-exactly-once-in-python-claim-due-posts-with-a-sqlite-lease-so-two-workers-never-4e02

## Related notes
- [[2026-09-30-a-select-that-returned-more-rows-than-its-limit]]
- [[2026-12-16-pay-out-exactly-once-a-conditional-update-as-a-lock-on-cloudflare-d1]]
- [[2026-12-05-putting-a-time-limit-on-batch-writes-in-a-plsql-api]]
- [[2026-09-19-the-postgres-job-claim-query-that-silently-claims-the-same-job-twice]]
- [[2026-11-25-merge-never-deletes-so-our-inventory-history-ran-40-high]]
- [[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]

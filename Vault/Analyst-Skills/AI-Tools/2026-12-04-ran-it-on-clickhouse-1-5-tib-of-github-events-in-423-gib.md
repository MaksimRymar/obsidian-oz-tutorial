---
title: 'Ran it on ClickHouse #1: 5 TiB of GitHub events in 423 GiB'
date: '2026-12-04'
source: https://dev.to/zlareb1/ran-it-on-clickhouse-1-5-tib-of-github-events-in-423-gib-579d
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-18-introduction-to-databases-and-sql-with-postgresql-window-functions-joins-ctes-and-subqueries-on-a-simple-hospital-databa]]'
- '[[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-09-30-a-select-that-returned-more-rows-than-its-limit]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
status: unread
---

> **TL;DR:** I ran one query on a public ClickHouse server, and it told me where 4.97 TiB of data went. The prompt was a Show HN this week. misa77 is a compressor that accepts slower compression in exchange for fast decoding. On the…

## What’s new and why it matters
I ran one query on a public ClickHouse server, and it told me where 4.97 TiB of data went. The prompt was a Show HN this week. misa77 is a compressor that accepts slower compression in exchange for fast decoding. On the Silesia corpus in its README, misa77 -3 decodes at 5,909 MB/s, lz4 1.11.0 at 2,551 MB/s and zstd 1.5.7 -1 at 905 MB/s. The price shows up on the other side: level 6 compresses at 1.79 MB/s. The README puts it plainly: misa77 levels with LZ4 and zstd-class ratios "decode roughly 2 times faster than their counterparts." That tradeoff is familiar to anyone who works on column stor…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/zlareb1/ran-it-on-clickhouse-1-5-tib-of-github-events-in-423-gib-579d

## Related notes
- [[2026-10-18-introduction-to-databases-and-sql-with-postgresql-window-functions-joins-ctes-and-subqueries-on-a-simple-hospital-databa]]
- [[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-09-30-a-select-that-returned-more-rows-than-its-limit]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]

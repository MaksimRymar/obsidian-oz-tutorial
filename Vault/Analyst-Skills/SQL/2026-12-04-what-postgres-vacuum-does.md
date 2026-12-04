---
title: What Postgres VACUUM Does
date: '2026-12-04'
source: https://beerus11.medium.com/what-postgres-vacuum-does-f002aab7c13b?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
- '[[2026-09-15-i-replaced-a-200-line-sql-report-with-a-prompt-then-i-put-the-sql-back]]'
- '[[2026-07-31-did-odysseus-use-postgres]]'
- '[[2026-11-06-using-claude-to-write-postgres-transactions-4-concurrency-traps-that-pass-every-single-user-test]]'
- '[[2026-05-21-sql-semi-joins-with-match-checks]]'
- '[[2026-09-03-i-looked-for-the-row-count-where-duckdb-beats-sqlite-there-isnt-one]]'
status: unread
---

> **TL;DR:** I updated every row of a 100,000-row table once. The table doubled in size, and VACUUM did not shrink it back. Continue reading on Medium »

## What’s new and why it matters
I updated every row of a 100,000-row table once. The table doubled in size, and VACUUM did not shrink it back. Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://beerus11.medium.com/what-postgres-vacuum-does-f002aab7c13b?source=rss------sql-5

## Related notes
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]
- [[2026-09-15-i-replaced-a-200-line-sql-report-with-a-prompt-then-i-put-the-sql-back]]
- [[2026-07-31-did-odysseus-use-postgres]]
- [[2026-11-06-using-claude-to-write-postgres-transactions-4-concurrency-traps-that-pass-every-single-user-test]]
- [[2026-05-21-sql-semi-joins-with-match-checks]]
- [[2026-09-03-i-looked-for-the-row-count-where-duckdb-beats-sqlite-there-isnt-one]]

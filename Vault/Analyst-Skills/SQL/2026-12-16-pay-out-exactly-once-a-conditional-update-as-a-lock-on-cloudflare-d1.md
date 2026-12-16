---
title: 'Pay out exactly once: a conditional UPDATE as a lock on Cloudflare D1'
date: '2026-12-16'
source: https://dev.to/tembop/pay-out-exactly-once-a-conditional-update-as-a-lock-on-cloudflare-d1-2jj7
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-10-29-two-requests-one-rule-two-rows-fixing-the-insert-where-not-exists-race-in-postgresql]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-11-26-querying-a-kafka-topic-with-sql-from-the-console]]'
- '[[2026-12-16-how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-it-stops]]'
- '[[2026-03-08-understanding-group-by-in-sql]]'
status: unread
---

> **TL;DR:** tembop runs a small play-money game called Balloon Pop: a multiplier climbs until the balloon pops, and you cash out before it does (coins are free and have no cash value). It runs on a Cloudflare Worker with D1, Cloudfl…

## What’s new and why it matters
tembop runs a small play-money game called Balloon Pop: a multiplier climbs until the balloon pops, and you cash out before it does (coins are free and have no cash value). It runs on a Cloudflare Worker with D1, Cloudflare's SQLite database. There is no game server holding state in memory. Every request is stateless, and many requests can arrive at the same moment the balloon pops. Each of them may notice "this round is over" and try to pay the winners. Pay twice and the ledger is wrong. This post is about the pattern that prevents that, and the two other places we used it. Rounds are created…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tembop/pay-out-exactly-once-a-conditional-update-as-a-lock-on-cloudflare-d1-2jj7

## Related notes
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-10-29-two-requests-one-rule-two-rows-fixing-the-insert-where-not-exists-race-in-postgresql]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-11-26-querying-a-kafka-topic-with-sql-from-the-console]]
- [[2026-12-16-how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-it-stops]]
- [[2026-03-08-understanding-group-by-in-sql]]

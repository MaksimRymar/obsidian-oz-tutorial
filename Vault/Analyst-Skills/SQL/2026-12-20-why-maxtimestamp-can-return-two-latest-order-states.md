---
title: Why MAX(timestamp) Can Return Two Latest Order States
date: '2026-12-20'
source: https://dev.to/danilo_antunez/why-maxtimestamp-can-return-two-latest-order-states-3m9i
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-12-14-two-payment-attempts-can-share-the-latest-timestamp]]'
- '[[2026-03-08-understanding-group-by-in-sql]]'
- '[[2026-11-28-stop-counting-n1-queries-by-eye-one-rule-finds-them-all]]'
- '[[2026-08-17-test-the-ai-generated-test-in-a-throwaway-two-version-server]]'
- '[[2026-12-04-claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box]]'
status: unread
---

> **TL;DR:** A support screen needs one status per order. Order A appears twice, once as pending and once as confirmed. Both rows have the latest timestamp. Here’s a small SQLite example you can run in an empty database. The example…

## What’s new and why it matters
A support screen needs one status per order. Order A appears twice, once as pending and once as confirmed. Both rows have the latest timestamp. Here’s a small SQLite example you can run in an empty database. The example assumes that the service assigns increasing event IDs in the order it accepts changes. It stores timestamps in UTC with second precision. CREATE TABLE events ( order_id TEXT , event_id INTEGER PRIMARY KEY , recorded_at TEXT , status TEXT ) ; INSERT INTO events VALUES ( 'A' , 41 , '2026-12-01 09:15:00' , 'pending' ) , ( 'A' , 42 , '2026-12-01 09:15:00' , 'confirmed' ) , ( 'B' ,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/danilo_antunez/why-maxtimestamp-can-return-two-latest-order-states-3m9i

## Related notes
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-12-14-two-payment-attempts-can-share-the-latest-timestamp]]
- [[2026-03-08-understanding-group-by-in-sql]]
- [[2026-11-28-stop-counting-n1-queries-by-eye-one-rule-finds-them-all]]
- [[2026-08-17-test-the-ai-generated-test-in-a-throwaway-two-version-server]]
- [[2026-12-04-claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box]]

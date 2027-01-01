---
title: 'Two people, one time slot: stopping double bookings in Postgres'
date: '2026-12-31'
source: https://dev.to/surrounders/two-people-one-time-slot-stopping-double-bookings-in-postgres-4ee2
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
- '[[2026-12-02-postgresql-19-is-out-5-features-developers-should-know]]'
- '[[2026-12-25-the-left-join-check-passed-why-does-the-csv-have-two-extra-rows]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
status: unread
---

> **TL;DR:** Two people open the same calendar. Both see Tuesday 18:00 as free. Both press "Book" in the same second. If your code first checks that the slot is free and then writes the booking, both checks can pass before either wri…

## What’s new and why it matters
Two people open the same calendar. Both see Tuesday 18:00 as free. Both press "Book" in the same second. If your code first checks that the slot is free and then writes the booking, both checks can pass before either write lands. Now one professional has two clients at the door. This is a classic race, and you will not see it in testing, because you test alone. Here is a short tour of what goes wrong with time slots, and what to do about each one. 1. Let the database say no A check in your application is good for a friendly message. It is not protection. Postgres can refuse overlapping booking…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/surrounders/two-people-one-time-slot-stopping-double-bookings-in-postgres-4ee2

## Related notes
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]
- [[2026-12-02-postgresql-19-is-out-5-features-developers-should-know]]
- [[2026-12-25-the-left-join-check-passed-why-does-the-csv-have-two-extra-rows]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]

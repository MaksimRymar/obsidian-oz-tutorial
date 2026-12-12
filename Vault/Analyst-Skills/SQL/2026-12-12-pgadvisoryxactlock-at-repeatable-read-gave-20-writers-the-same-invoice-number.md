---
title: pg_advisory_xact_lock at REPEATABLE READ gave 20 writers the same invoice number
date: '2026-12-12'
source: https://dev.to/sunnatulla_dev/pgadvisoryxactlock-at-repeatable-read-gave-20-writers-the-same-invoice-number-40bd
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-09-14-postgres-advisory-locks-are-not-the-lock-you-think]]'
- '[[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]'
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
- '[[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
status: unread
---

> **TL;DR:** Advisory locks are back in fashion on this site, and for good reason: pg_advisory_xact_lock(key) is the easiest way to say "one writer at a time" in Postgres without inventing a lock table. The classic use is gapless num…

## What’s new and why it matters
Advisory locks are back in fashion on this site, and for good reason: pg_advisory_xact_lock(key) is the easiest way to say "one writer at a time" in Postgres without inventing a lock table. The classic use is gapless numbers, like invoice #1041 then #1042, where a sequence won't do because sequences leave gaps on rollback. The pattern looks like this: begin ; select pg_advisory_xact_lock ( 1 ) ; select coalesce ( max ( no ) , 0 ) + 1 from invoices ; -- next number insert into invoices ( no ) values ( . . . ) ; commit ; It works. Until someone runs it at REPEATABLE READ. What I measured Postgre…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/sunnatulla_dev/pgadvisoryxactlock-at-repeatable-read-gave-20-writers-the-same-invoice-number-40bd

## Related notes
- [[2026-09-14-postgres-advisory-locks-are-not-the-lock-you-think]]
- [[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]
- [[2026-11-17-sql-server-isolation-levels-explained-with-nolock-and-rcsi]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]

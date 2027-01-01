---
title: 'Usage Credits That Survive Failed Jobs: PostgreSQL and RQ'
date: '2026-12-31'
source: https://dev.to/badreddine_outla/usage-credits-that-survive-failed-jobs-postgresql-and-rq-dhb
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-11-27-designing-a-reward-points-ledger-earn-bonus-and-redeem-without-breaking-balances]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]'
- '[[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]'
- '[[2026-12-25-currentsettinguuid-fails-only-after-set-local-the-setting-comes-back-as-an-empty-string-not-null]]'
- '[[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]'
status: unread
---

> **TL;DR:** If users pay per operation, two bugs will cost you trust: spending more credits than they own, and losing credits when a job crashes. A small ledger solves both. The code below is a compact example of the pattern, using…

## What’s new and why it matters
If users pay per operation, two bugs will cost you trust: spending more credits than they own, and losing credits when a job crashes. A small ledger solves both. The code below is a compact example of the pattern, using psycopg 3. Schema CREATE TABLE users ( id bigserial PRIMARY KEY, credits integer NOT NULL DEFAULT 0 CHECK (credits >= 0) ); CREATE TABLE credit_transactions ( id bigserial PRIMARY KEY, user_id bigint NOT NULL REFERENCES users(id), job_id uuid NOT NULL, kind text NOT NULL CHECK (kind IN ('debit', 'refund')), amount integer NOT NULL, created_at timestamptz NOT NULL DEFAULT now(),…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/badreddine_outla/usage-credits-that-survive-failed-jobs-postgresql-and-rq-dhb

## Related notes
- [[2026-11-27-designing-a-reward-points-ledger-earn-bonus-and-redeem-without-breaking-balances]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-12-28-the-left-join-gotcha-that-quietly-drops-rows-and-a-simple-mental-model-for-sql-joins]]
- [[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]
- [[2026-12-25-currentsettinguuid-fails-only-after-set-local-the-setting-comes-back-as-an-empty-string-not-null]]
- [[2026-12-29-why-where-status-x-drops-null-rows-in-sql]]

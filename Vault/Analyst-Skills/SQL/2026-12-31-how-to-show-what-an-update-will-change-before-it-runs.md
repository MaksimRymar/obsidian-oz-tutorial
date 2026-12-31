---
title: How to show what an UPDATE will change before it runs
date: '2026-12-31'
source: https://dev.to/just_ritik/how-to-show-what-an-update-will-change-before-it-runs-1em9
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-10-15-why-my-database-client-makes-you-review-every-edit-before-it-runs]]'
- '[[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]'
- '[[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]'
- '[[2026-12-16-how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-it-stops]]'
status: unread
---

> **TL;DR:** You write an UPDATE, check the WHERE twice, run it, and see "412 rows affected". You expected 4. I built an open source database client, DB Studio, partly to stop that moment. Here is how its preview works, and where it…

## What’s new and why it matters
You write an UPDATE, check the WHERE twice, run it, and see "412 rows affected". You expected 4. I built an open source database client, DB Studio, partly to stop that moment. Here is how its preview works, and where it doesn't. Let the database work it out My first question was how to know the new values. Take this: UPDATE products SET price = ROUND ( price * 1.1 , 2 ) WHERE category = 'Coffee' ; You could parse the SQL and calculate the result yourself. Then you need your own version of ROUND , of every other function, and of each database's type rules. The database already knows all that, s…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/just_ritik/how-to-show-what-an-update-will-change-before-it-runs-1em9

## Related notes
- [[2026-10-15-why-my-database-client-makes-you-review-every-edit-before-it-runs]]
- [[2026-11-28-what-vacuum-actually-does-in-postgres-and-why-it-falls-behind]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]
- [[2026-11-11-i-built-generaterealdata-a-test-data-generator-where-keys-totals-and-rules-hold-across-tables]]
- [[2026-12-16-how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-it-stops]]

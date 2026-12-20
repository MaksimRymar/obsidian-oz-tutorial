---
title: SQL Features That Replace App Code
date: '2026-12-19'
source: https://dev.to/tl77/sql-features-that-replace-app-code-1kg3
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]'
status: unread
---

> **TL;DR:** Originally published on Medium: https://medium.com/@tl77/sql-features-that-replace-app-code-0a6924ac9b5a RETURNING, ON CONFLICT, FILTER, DISTINCT ON, window functions, generate_series and LATERAL: each one deletes a loop…

## What’s new and why it matters
Originally published on Medium: https://medium.com/@tl77/sql-features-that-replace-app-code-0a6924ac9b5a RETURNING, ON CONFLICT, FILTER, DISTINCT ON, window functions, generate_series and LATERAL: each one deletes a loop or an extra query you wrote in your backend. Short examples, plus when to keep the logic in code. // Find the latest order for each customer const orders = await db . query ( 'SELECT * FROM orders ORDER BY created_at DESC' ) ; const latest = { } ; for ( const order of orders . rows ) { if ( ! latest [ order . customer_id ] ) { latest [ order . customer_id ] = order ; } } Nothi…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tl77/sql-features-that-replace-app-code-1kg3

## Related notes
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-08-12-sql-window-functions-how-to-get-the-top-row-per-group]]

---
title: Postgres 19 Fixes the Get-or-Create Race
date: '2026-12-31'
source: https://medium.com/codex/postgres-19-fixes-the-get-or-create-race-b2c1551f9914?source=rss------sql-5
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-20-stop-writing-select-then-insert-postgres-upserts-in-one-statement]]'
- '[[2026-10-24-your-postgres-get-or-create-has-a-race-postgres-19s-on-conflict-do-select-closes-it]]'
- '[[2026-11-06-i-sent-50-requests-to-create-one-customer-postgres-saved-49-copies]]'
- '[[2026-09-06-your-audit-log-is-probably-lying-to-you-postgres-18-fixes-it-in-one-statement]]'
- '[[2026-12-02-postgresql-19-is-out-5-features-developers-should-know]]'
- '[[2026-11-28-postgresql-19-on-conflict-do-select-vs-django-getorcreate]]'
status: unread
---

> **TL;DR:** INSERT … ON CONFLICT DO SELECT returns the existing row in one statement. What it replaces (the SELECT-then-INSERT race and the DO UPDATE… Continue reading on CodeX »

## What’s new and why it matters
INSERT … ON CONFLICT DO SELECT returns the existing row in one statement. What it replaces (the SELECT-then-INSERT race and the DO UPDATE… Continue reading on CodeX »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/codex/postgres-19-fixes-the-get-or-create-race-b2c1551f9914?source=rss------sql-5

## Related notes
- [[2026-11-20-stop-writing-select-then-insert-postgres-upserts-in-one-statement]]
- [[2026-10-24-your-postgres-get-or-create-has-a-race-postgres-19s-on-conflict-do-select-closes-it]]
- [[2026-11-06-i-sent-50-requests-to-create-one-customer-postgres-saved-49-copies]]
- [[2026-09-06-your-audit-log-is-probably-lying-to-you-postgres-18-fixes-it-in-one-statement]]
- [[2026-12-02-postgresql-19-is-out-5-features-developers-should-know]]
- [[2026-11-28-postgresql-19-on-conflict-do-select-vs-django-getorcreate]]

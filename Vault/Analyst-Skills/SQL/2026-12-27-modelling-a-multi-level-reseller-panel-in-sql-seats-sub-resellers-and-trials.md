---
title: 'Modelling a multi-level reseller panel in SQL: seats, sub-resellers and trials'
date: '2026-12-27'
source: https://dev.to/jemmy_lowra/modelling-a-multi-level-reseller-panel-in-sql-seats-sub-resellers-and-trials-5g77
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
status: unread
---

> **TL;DR:** I'm a tech and entertainment fan, and I like working out how the tools behind everyday services are built. Reseller panels are a fun one. They look like simple CRUD apps until a reseller can create other resellers. Then…

## What’s new and why it matters
I'm a tech and entertainment fan, and I like working out how the tools behind everyday services are built. Reseller panels are a fun one. They look like simple CRUD apps until a reseller can create other resellers. Then three questions appear: How many clients can this account still activate? What does the whole tree below an account look like? How do you stop two requests from taking the last free place? Here is a small data model that answers all three. The code runs on SQLite, so you can paste it into a file and try it. I note what changes on PostgreSQL. The rules An account has a seat limi…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jemmy_lowra/modelling-a-multi-level-reseller-panel-in-sql-seats-sub-resellers-and-trials-5g77

## Related notes
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]

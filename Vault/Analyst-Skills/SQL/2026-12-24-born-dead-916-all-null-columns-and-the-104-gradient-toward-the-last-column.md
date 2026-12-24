---
title: 'Born Dead: 916 All-NULL Columns and the 104 Gradient Toward the Last Column'
date: '2026-12-24'
source: https://dev.to/soccerdream_ai/born-dead-916-all-null-columns-and-the-104x-gradient-toward-the-last-column-4g9n
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-15-the-list-shows-two-numbers-so-the-query-digs-them-out-of-the-json-instead-of-loading-a-hundred-attempts]]'
- '[[2026-12-15-xmin-says-who-wrote-the-row-updatedat-says-when-on-88-of-this-ledger-they-disagree]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-12-11-your-newest-backup-holds-one-row-a-restore-coverage-audit-of-253-snapshot-tables]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
status: unread
---

> **TL;DR:** A nullable column is only half a schema promise. The ALTER TABLE ... ADD COLUMN half is cheap: PostgreSQL records the definition without touching a row. The other half needs a writer, and nothing forces one to show up. O…

## What’s new and why it matters
A nullable column is only half a schema promise. The ALTER TABLE ... ADD COLUMN half is cheap: PostgreSQL records the definition without touching a row. The other half needs a writer, and nothing forces one to show up. On 2026-12-24, 916 of the 21,957 columns measured by planner statistics in the SoccerDream AI production schema held null_frac = 1.0 : not one non-null value in the whole table at its last ANALYZE. The placement is what makes the number worth auditing. These are not a trailing batch of speculative migrations. The dead share climbs 104× from the first tenth of the column order to…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/soccerdream_ai/born-dead-916-all-null-columns-and-the-104x-gradient-toward-the-last-column-4g9n

## Related notes
- [[2026-10-15-the-list-shows-two-numbers-so-the-query-digs-them-out-of-the-json-instead-of-loading-a-hundred-attempts]]
- [[2026-12-15-xmin-says-who-wrote-the-row-updatedat-says-when-on-88-of-this-ledger-they-disagree]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-12-11-your-newest-backup-holds-one-row-a-restore-coverage-audit-of-253-snapshot-tables]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]

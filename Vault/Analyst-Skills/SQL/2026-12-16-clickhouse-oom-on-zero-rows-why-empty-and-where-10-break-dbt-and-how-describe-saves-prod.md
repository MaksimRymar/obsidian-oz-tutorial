---
title: 'ClickHouse OOM on Zero Rows: Why EMPTY and WHERE 1=0 Break dbt, and How DESCRIBE()
  Saves Prod'
date: '2026-12-16'
source: https://dev.to/de_punk/clickhouse-oom-on-zero-rows-why-empty-and-where-10-break-dbt-and-how-describe-saves-prod-19i2
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
related:
- '[[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]'
- '[[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-10-01-sql-window-functions-explained]]'
- '[[2026-04-23-i-built-a-browser-only-sql-practice-tool-because-installing-dbeaver-is-a-productivity-tax]]'
- '[[2026-05-31-i-didnt-have-a-pc-for-my-database-class-so-i-built-my-own-t-sql-sandbox-in-the-browser]]'
status: unread
---

> **TL;DR:** You know that feeling when you're staring at a red CI pipeline and it hits just like garage band practice - you haven't even struck a chord yet, and your amp is already screaming with feedback and blowing the fuses for t…

## What’s new and why it matters
You know that feeling when you're staring at a red CI pipeline and it hits just like garage band practice - you haven't even struck a chord yet, and your amp is already screaming with feedback and blowing the fuses for the whole building. That's pretty much how our ClickHouse v24 DWH managed by dbt went down recently. And it didn't choke on a gnarly three-year backfill or some cursed cross-join. The server crashed with MEMORY_LIMIT_EXCEEDED while dbt was trying to spin up an empty temp table. Zero rows. Literally nothing. Let's dig into why the good old SQL tricks fall flat here, what ClickHou…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/de_punk/clickhouse-oom-on-zero-rows-why-empty-and-where-10-break-dbt-and-how-describe-saves-prod-19i2

## Related notes
- [[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]
- [[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-10-01-sql-window-functions-explained]]
- [[2026-04-23-i-built-a-browser-only-sql-practice-tool-because-installing-dbeaver-is-a-productivity-tax]]
- [[2026-05-31-i-didnt-have-a-pc-for-my-database-class-so-i-built-my-own-t-sql-sandbox-in-the-browser]]

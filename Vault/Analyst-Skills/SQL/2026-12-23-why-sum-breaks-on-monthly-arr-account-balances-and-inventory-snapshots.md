---
title: Why SUM() breaks on monthly ARR, account balances, and inventory snapshots
date: '2026-12-23'
source: https://dev.to/datahashi/why-sum-breaks-on-monthly-arr-account-balances-and-inventory-snapshots-60p
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
related:
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
- '[[2026-09-16-the-data-modeling-concepts-nobody-mentions-after-star-schema-101]]'
- '[[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-09-23-special-dimensions-junk-degenerate-role-playing-conformed-dimensions]]'
status: unread
---

> **TL;DR:** If you ask a database to sum daily sales across January, February, and March, you get Q1 sales. That works because sales are additive — you can add them across every dimension, including time. Now run the exact same SUM(…

## What’s new and why it matters
If you ask a database to sum daily sales across January, February, and March, you get Q1 sales. That works because sales are additive — you can add them across every dimension, including time. Now run the exact same SUM() on Monthly Recurring Revenue (MRR), warehouse inventory counts, or customer bank balances. The query succeeds. The chart renders cleanly. And your Q1 metric is suddenly inflated by 3× . This is the semi-additive metric trap , and it is one of the easiest ways for two dashboards — or an automated analytics assistant — to disagree loudly while reading the exact same snapshot ta…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/datahashi/why-sum-breaks-on-monthly-arr-account-balances-and-inventory-snapshots-60p

## Related notes
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
- [[2026-09-16-the-data-modeling-concepts-nobody-mentions-after-star-schema-101]]
- [[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-09-23-special-dimensions-junk-degenerate-role-playing-conformed-dimensions]]

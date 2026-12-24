---
title: Five rows, $190. Which invoices did this SQL JOIN lose?
date: '2026-12-24'
source: https://dev.to/bracketfinch/five-rows-190-which-invoices-did-this-sql-join-lose-oaa
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
- '[[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]'
status: unread
---

> **TL;DR:** Your ledger has five rows totaling $190. So does the CSV you’re about to send to billing. Would you sign off? Here’s the rule. Every invoice must appear exactly once , even if it has no activity. Each branch issues its o…

## What’s new and why it matters
Your ledger has five rows totaling $190. So does the CSV you’re about to send to billing. Would you sign off? Here’s the rule. Every invoice must appear exactly once , even if it has no activity. Each branch issues its own invoice numbers, so A-101 and B-101 are different invoices. Where the $100 went An inner join gives you one row per matching event. A-101 has two events, so its $40 appears twice. B-101 has none, so its $35 disappears. The same thing happens to the two invoices numbered 102. The extra $100 in branch A exactly offsets the missing $100 in branch B. Even the row counts match. F…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bracketfinch/five-rows-190-which-invoices-did-this-sql-join-lose-oaa

## Related notes
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
- [[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-08-22-where-to-get-a-sample-database-to-practice-sql-and-how-to-check-it-loaded]]

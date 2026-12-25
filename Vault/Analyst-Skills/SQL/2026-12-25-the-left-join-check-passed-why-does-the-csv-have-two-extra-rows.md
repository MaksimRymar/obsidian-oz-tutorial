---
title: The LEFT JOIN check passed. Why does the CSV have two extra rows?
date: '2026-12-25'
source: https://dev.to/bracketfinch/the-left-join-check-passed-why-does-the-csv-have-two-extra-rows-4n9c
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-12-24-five-rows-190-which-invoices-did-this-sql-join-lose]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]'
- '[[2026-05-20-learning-sql-as-if-you-built-it-yourself]]'
status: unread
---

> **TL;DR:** Billing needs a CSV for branches A and B. All five invoices in the ledger appear exactly once in the file, each for the right amount. Both totals are $190 . Then someone asks, “Why are there seven rows?” Does every CSV r…

## What’s new and why it matters
Billing needs a CSV for branches A and B. All five invoices in the ledger appear exactly once in the file, each for the right amount. Both totals are $190 . Then someone asks, “Why are there seven rows?” Does every CSV row belong? Last time , we started with the ledger so a missing invoice would still show up. Here’s a new export for the same five invoices. A ledger-first LEFT JOIN can account for every invoice it starts with. It can’t show a key that exists only in the CSV. The row count tells us to stop. Which two lines should we send back to the person who generated the file? Start with the…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bracketfinch/the-left-join-check-passed-why-does-the-csv-have-two-extra-rows-4n9c

## Related notes
- [[2026-12-24-five-rows-190-which-invoices-did-this-sql-join-lose]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]
- [[2026-05-20-learning-sql-as-if-you-built-it-yourself]]

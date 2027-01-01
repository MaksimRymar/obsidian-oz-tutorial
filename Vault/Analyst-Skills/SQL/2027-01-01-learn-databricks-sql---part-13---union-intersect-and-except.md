---
title: Learn Databricks SQL - Part 13 - UNION, INTERSECT and EXCEPT
date: '2027-01-01'
source: https://dev.to/stefanko-ch/learn-databricks-sql-part-13-union-intersect-and-except-3k3j
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-29-learn-databricks-sql---part-10---join-inner-left-right-full-cross]]'
- '[[2026-12-30-learn-databricks-sql---part-11---semi-join-anti-join-and-lateral]]'
- '[[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]'
- '[[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
status: unread
---

> **TL;DR:** Some customers of the bike rental have rented a cargo bike, some an e-bike. Who has rented one or the other? Who both? And who a cargo bike, but never an e-bike? A join puts two tables side by side. The set operators UNI…

## What’s new and why it matters
Some customers of the bike rental have rented a cargo bike, some an e-bike. Who has rented one or the other? Who both? And who a cargo bike, but never an e-bike? A join puts two tables side by side. The set operators UNION , INTERSECT and EXCEPT take two results with the same number of columns and matching types, and make one out of them. The simplest case is UNION ALL , here next to a join: Every query on the bike rental ran on a Databricks SQL warehouse, and every result table is what came back. The short version query1 UNION ALL query2 -- all rows of both query1 UNION query2 -- all rows of…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/stefanko-ch/learn-databricks-sql-part-13-union-intersect-and-except-3k3j

## Related notes
- [[2026-12-29-learn-databricks-sql---part-10---join-inner-left-right-full-cross]]
- [[2026-12-30-learn-databricks-sql---part-11---semi-join-anti-join-and-lateral]]
- [[2026-09-25-5-sql-patterns-that-run-fine-and-still-return-the-wrong-answer]]
- [[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-09-16-sql-joins-with-examples-of-each]]

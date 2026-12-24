---
title: A LEFT JOIN with one WHERE filter returned 2 of 4 rows, with no error
date: '2026-12-24'
source: https://dev.to/autocatsol/a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error-kl3
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]'
- '[[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-05-review-ai-generated-sql-before-you-trust-the-number-a-checklist-with-a-runnable-fixture]]'
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
status: unread
---

> **TL;DR:** Four orders were in the table, three matched a customer, and one pointed at a customer id that did not exist. The query was a LEFT JOIN, written to keep every order. Adding one condition on the joined table in WHERE retu…

## What’s new and why it matters
Four orders were in the table, three matched a customer, and one pointed at a customer id that did not exist. The query was a LEFT JOIN, written to keep every order. Adding one condition on the joined table in WHERE returned two rows, and nothing warned that the other two had gone. The join was not broken. The filter was asked a question only matched rows can answer. WHERE runs after the join has already made its NULLs A LEFT JOIN keeps every row on the left and fills the right side with NULL where no row matched. WHERE runs next, and it keeps only the rows whose condition is true. For the ord…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/autocatsol/a-left-join-with-one-where-filter-returned-2-of-4-rows-with-no-error-kl3

## Related notes
- [[2026-11-05-sql-inner-join-vs-left-join-vs-right-join-vs-full-outer-join-differences-with-examples-tested-in-mysql-84-and-sqlite]]
- [[2026-12-16-null-in-sql-5-queries-that-lose-rows-without-an-error]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-05-review-ai-generated-sql-before-you-trust-the-number-a-checklist-with-a-runnable-fixture]]
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]

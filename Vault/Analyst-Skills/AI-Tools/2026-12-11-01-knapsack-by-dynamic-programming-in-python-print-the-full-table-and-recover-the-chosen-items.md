---
title: '0/1 Knapsack by dynamic programming in Python: print the full table and recover
  the chosen items'
date: '2026-12-11'
source: https://dev.to/gtuhero/01-knapsack-by-dynamic-programming-in-python-print-the-full-table-and-recover-the-chosen-items-3f0f
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]'
- '[[2026-06-13-top-12-sql-interview-problems-for-data-engineers-with-answers]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-09-07-building-a-defi-yield-scanner-with-python-and-ai]]'
- '[[2026-04-20-the-latest-bug-that-silently-duplicated-transaction-ids-in-production]]'
- '[[2026-07-01-how-to-write-a-python-script-that-finds-cannibalized-queries-in-a-search-console-export]]'
status: unread
---

> **TL;DR:** The 0/1 knapsack problem is a favourite dynamic programming question. The table is not hard, but students often stop at the maximum value even when the question also asks which items were chosen. This script prints the t…

## What’s new and why it matters
The 0/1 knapsack problem is a favourite dynamic programming question. The table is not hard, but students often stop at the maximum value even when the question also asks which items were chosen. This script prints the table and then walks back through it to find the items. The instance Item Weight Value 1 2 12 2 1 10 3 3 20 4 2 15 Capacity W = 5. The code items = [ ( 2 , 12 ) , ( 1 , 10 ) , ( 3 , 20 ) , ( 2 , 15 ) ] # (weight, value), item numbers 1..4 W = 5 n = len ( items ) K = [ [ 0 ] * ( W + 1 ) for _ in range ( n + 1 ) ] for i in range ( 1 , n + 1 ) : w , v = items [ i - 1 ] for c in ran…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gtuhero/01-knapsack-by-dynamic-programming-in-python-print-the-full-table-and-recover-the-chosen-items-3f0f

## Related notes
- [[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]
- [[2026-06-13-top-12-sql-interview-problems-for-data-engineers-with-answers]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-09-07-building-a-defi-yield-scanner-with-python-and-ai]]
- [[2026-04-20-the-latest-bug-that-silently-duplicated-transaction-ids-in-production]]
- [[2026-07-01-how-to-write-a-python-script-that-finds-cannibalized-queries-in-a-search-console-export]]

---
title: A C# Pagination Test That Passes Until Someone Creates an Order
date: '2026-12-28'
source: https://dev.to/najeebullah/a-c-pagination-test-that-passes-until-someone-creates-an-order-1ll0
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
- '[[2026-12-26-stable-sql-pagination-needs-a-tie-breaker]]'
- '[[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]'
- '[[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]'
- '[[2026-12-24-the-next-page-after-null]]'
- '[[2026-12-22-spot-the-bug-skiptake-without-orderby-returns-different-rows]]'
status: unread
---

> **TL;DR:** An orders API returns two rows on every page. Both requests succeed, yet the customer sees order 104 twice. Here’s the smallest version I could reproduce without a database. Save this file as Paging.cs. With the .NET 10…

## What’s new and why it matters
An orders API returns two rows on every page. Both requests succeed, yet the customer sees order 104 twice. Here’s the smallest version I could reproduce without a database. Save this file as Paging.cs. With the .NET 10 SDK, run dotnet run --file Paging.cs . #:property PublishAot=false // .NET 10 SDK. Run with dotnet run --file Paging.cs var orders = new List < int > { 105 , 104 , 103 , 102 , 101 } ; var first = orders . Take ( 2 ) . ToArray ( ) ; orders . Insert ( 0 , 106 ) ; var offset = orders . Skip ( 2 ) . Take ( 2 ) . ToArray ( ) ; var cursor = orders . Where ( id => id < first [ ^ 1 ] )…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/najeebullah/a-c-pagination-test-that-passes-until-someone-creates-an-order-1ll0

## Related notes
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]
- [[2026-12-26-stable-sql-pagination-needs-a-tie-breaker]]
- [[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]
- [[2026-12-15-offset-pagination-breaks-at-scale-cursors-dont]]
- [[2026-12-24-the-next-page-after-null]]
- [[2026-12-22-spot-the-bug-skiptake-without-orderby-returns-different-rows]]

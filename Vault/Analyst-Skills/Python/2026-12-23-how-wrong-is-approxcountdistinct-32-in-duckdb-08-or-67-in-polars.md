---
title: How Wrong Is approx_count_distinct? 3.2% in DuckDB, 0.8% or 6.7% in Polars
date: '2026-12-23'
source: https://medium.com/@nazmul_hasan/how-wrong-is-approx-count-distinct-3-2-in-duckdb-0-8-or-6-7-in-polars-5580f8bee0b9?source=rss------sql-5
domain: Python
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-20-count-countcolumn-and-countdistinct-three-different-questions]]'
- '[[2026-11-03-using-claude-to-write-postgres-queries-4-null-traps-that-return-wrong-answers-without-an-error]]'
- '[[2026-05-19-a-10-step-checklist-to-sql-server-performance-tuning]]'
- '[[2026-07-20-the-sql-that-lies-to-you-7-bugs-that-corrupt-your-data-without-ever-throwing-an-error]]'
- '[[2026-03-16-nl-to-sql-with-llms-4-layers-of-defense-against-prompt-injection]]'
- '[[2026-12-15-from-text-to-sql-to-an-instrumented-analytical-mcp-right-numbers-wrong-answers]]'
status: unread
---

> **TL;DR:** I ran 8,340 trials per engine against known distinct counts. Polars answers from a 16,384-register sketch on an eager DataFrame and from a… Continue reading on Medium »

## What’s new and why it matters
I ran 8,340 trials per engine against known distinct counts. Polars answers from a 16,384-register sketch on an eager DataFrame and from a… Continue reading on Medium »

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://medium.com/@nazmul_hasan/how-wrong-is-approx-count-distinct-3-2-in-duckdb-0-8-or-6-7-in-polars-5580f8bee0b9?source=rss------sql-5

## Related notes
- [[2026-12-20-count-countcolumn-and-countdistinct-three-different-questions]]
- [[2026-11-03-using-claude-to-write-postgres-queries-4-null-traps-that-return-wrong-answers-without-an-error]]
- [[2026-05-19-a-10-step-checklist-to-sql-server-performance-tuning]]
- [[2026-07-20-the-sql-that-lies-to-you-7-bugs-that-corrupt-your-data-without-ever-throwing-an-error]]
- [[2026-03-16-nl-to-sql-with-llms-4-layers-of-defense-against-prompt-injection]]
- [[2026-12-15-from-text-to-sql-to-an-instrumented-analytical-mcp-right-numbers-wrong-answers]]

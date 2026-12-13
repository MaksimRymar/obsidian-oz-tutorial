---
title: 'Your Agent Reported $2,260,395 in Revenue. The Ledger Says $819,317: It Joined
  One Table Too Many'
date: '2026-12-12'
source: https://dev.to/yuya_ai_lab/your-agent-reported-2260395-in-revenue-the-ledger-says-819317-it-joined-one-table-too-many-1f80
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** The report was clean, and 176% too high A reporting agent was asked for revenue by region for November. It came back with five rows, five regions, every figure formatted to the cent, and a total of $2,260,395.53 . The le…

## What’s new and why it matters
The report was clean, and 176% too high A reporting agent was asked for revenue by region for November. It came back with five rows, five regions, every figure formatted to the cent, and a total of $2,260,395.53 . The ledger for the same month says $819,317.45 . The difference is $1,441,078.08 — the report is 175.89% too high, and every single row is wrong by roughly the same factor: Region Ledger Agent's report Gap emea $170,669.37 $477,760.79 +179.9% na $172,852.18 $467,381.98 +170.4% latam $230,458.28 $647,286.11 +180.9% apac $183,869.67 $510,852.61 +177.8% (unknown) $61,467.95 $157,114.04…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yuya_ai_lab/your-agent-reported-2260395-in-revenue-the-ledger-says-819317-it-joined-one-table-too-many-1f80

## Related notes
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-12-03-crows-foot-notation-a-visual-cheat-sheet]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

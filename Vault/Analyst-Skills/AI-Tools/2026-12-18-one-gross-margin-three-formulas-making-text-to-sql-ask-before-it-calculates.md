---
title: 'One "gross margin", three formulas: making text-to-SQL ask before it calculates'
date: '2026-12-18'
source: https://dev.to/tuoxie2046/one-gross-margin-three-formulas-making-text-to-sql-ask-before-it-calculates-4om9
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-07-your-text-to-sql-agent-picks-tables-before-security-runs-heres-the-fix]]'
- '[[2026-09-28-your-dashboard-is-green-and-the-number-is-wrong-the-sql-checks-i-schedule-next-to-every-metric]]'
- '[[2026-08-28-an-erd-mcp-server-ai-agents-that-follow-your-naming-standard]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-09-15-sql-joins-explained]]'
status: unread
---

> **TL;DR:** If you have put a text-to-SQL assistant in front of business users, you have probably seen this. Someone asks for "last month's gross margin by product line". The system returns a clean table within seconds. The numbers…

## What’s new and why it matters
If you have put a text-to-SQL assistant in front of business users, you have probably seen this. Someone asks for "last month's gross margin by product line". The system returns a clean table within seconds. The numbers look reasonable. Then finance compares them with their monthly report and they are off by several points. Usually the SQL is fine. It runs, the joins are valid, the aggregation is correct for what it does. The problem is that "gross margin" is not one thing: Sales counts all orders. Finance only counts delivered orders. Sales looks at actual margin. The finance monthly report u…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/tuoxie2046/one-gross-margin-three-formulas-making-text-to-sql-ask-before-it-calculates-4om9

## Related notes
- [[2026-09-07-your-text-to-sql-agent-picks-tables-before-security-runs-heres-the-fix]]
- [[2026-09-28-your-dashboard-is-green-and-the-number-is-wrong-the-sql-checks-i-schedule-next-to-every-metric]]
- [[2026-08-28-an-erd-mcp-server-ai-agents-that-follow-your-naming-standard]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-09-15-sql-joins-explained]]

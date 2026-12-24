---
title: 'PL 300 Pro Tip: DAX Filter Context Trap'
date: '2026-12-23'
source: https://dev.to/isaac_golan/pl-300-pro-tip-dax-filter-context-trap-4149
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#sql'
related:
- '[[2026-12-23-pl-300-pro-tip-star-schema-beats-flat-table]]'
- '[[2026-12-23-the-traps-that-decide-your-score-in-power-bi-fabric-sql-azure-and-bi]]'
- '[[2026-12-20-star-schema-in-plain-english-the-modeling-pattern-behind-every-fast-power-bi-report]]'
- '[[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]'
- '[[2026-11-22-compare-cv-library-salaries-in-python-check-which-vacancies-survive-the-filter]]'
- '[[2026-04-28-i-built-a-natural-language-to-sql-generator-with-langchain-groq-and-streamlit-full-tutorial]]'
status: unread
---

> **TL;DR:** Card shows Online Sales 800 while Retail is selected and Total Sales shows 400. Problem is usually filter logic inside measure, not visual bug. Check CALCULATE, ALL, REMOVEFILTERS, KEEPFILTERS and relationship direction.…

## What’s new and why it matters
Card shows Online Sales 800 while Retail is selected and Total Sales shows 400. Problem is usually filter logic inside measure, not visual bug. Check CALCULATE, ALL, REMOVEFILTERS, KEEPFILTERS and relationship direction. Write measure intent in plain English before DAX. Production rule: every measure must state which filters it respects and which filters it ignores. Question: which DAX function confused you most? Disclosure: Isaac Golan is the instructor and earns revenue from paid enrollments in this paid Udemy course: https://www.udemy.com/course/pl-300-microsoft-power-bi-data-analyst-certif…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/isaac_golan/pl-300-pro-tip-dax-filter-context-trap-4149

## Related notes
- [[2026-12-23-pl-300-pro-tip-star-schema-beats-flat-table]]
- [[2026-12-23-the-traps-that-decide-your-score-in-power-bi-fabric-sql-azure-and-bi]]
- [[2026-12-20-star-schema-in-plain-english-the-modeling-pattern-behind-every-fast-power-bi-report]]
- [[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]
- [[2026-11-22-compare-cv-library-salaries-in-python-check-which-vacancies-survive-the-filter]]
- [[2026-04-28-i-built-a-natural-language-to-sql-generator-with-langchain-groq-and-streamlit-full-tutorial]]

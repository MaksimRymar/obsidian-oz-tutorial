---
title: 'Agent Least-Privilege Kit: GRANTs From the SQL Your AI Agent Actually Ran'
date: '2026-12-28'
source: https://dev.to/leandrocaladoapiglitch/agent-least-privilege-kit-grants-from-the-sql-your-ai-agent-actually-ran-4epf
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#zendesk'
related:
- '[[2026-12-28-is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-10-02-your-rls-policy-returns-zero-rows-the-view-next-to-it-returns-two]]'
- '[[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]'
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]'
status: unread
---

> **TL;DR:** Free kit · Data engineering + AI agents · December 6, 2026 · By Leandro Calado Give every data agent its own database role, and size that role from the SQL the agent actually ran. The Agent Least-Privilege Kit reads the…

## What’s new and why it matters
Free kit · Data engineering + AI agents · December 6, 2026 · By Leandro Calado Give every data agent its own database role, and size that role from the SQL the agent actually ran. The Agent Least-Privilege Kit reads the agent's query log, prints the minimal PostgreSQL GRANTs, and lists every privilege its current login holds but never used. In the sample that ships with the kit, a revenue-reporting agent reads three tables and maintains one staging table. It used 7 table privileges. The shared service account it logged in with holds 35, so 28 of them were never used, including write access to…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/leandrocaladoapiglitch/agent-least-privilege-kit-grants-from-the-sql-your-ai-agent-actually-ran-4epf

## Related notes
- [[2026-12-28-is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-10-02-your-rls-policy-returns-zero-rows-the-view-next-to-it-returns-two]]
- [[2026-10-24-sql-the-monthly-revenue-report-in-five-lines-group-by-month-instead-of-a-spreadsheet-every-month-end]]
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]

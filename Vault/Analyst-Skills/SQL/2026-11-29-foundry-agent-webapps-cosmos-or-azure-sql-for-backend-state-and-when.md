---
title: 'Foundry Agent Webapps: Cosmos or Azure SQL for Backend State, and When?'
date: '2026-11-29'
source: https://dev.to/geekindata/foundry-agent-webapps-cosmos-or-azure-sql-for-backend-state-and-when-kj1
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-07-migration-diary-fail-closed-on-agent-json-before-you-leave-the-paid-model]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-10-04-replacing-azure-data-studio-8-sql-clients-priced-for-a-5-dev-team]]'
- '[[2026-10-28-python-google-sheets-on-autopilot-why-your-script-dies-after-7-days-and-4-more-errors]]'
- '[[2026-10-27-ai-agents-can-run-sql-now-where-should-database-teams-draw-the-line]]'
- '[[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]'
status: unread
---

> **TL;DR:** I used AI tools to help draft and edit this post. I checked the facts and the wording, and the original lives at geekindata.com . The diagrams are on that page. Two store planes; one product API Key takeaways Split app-o…

## What’s new and why it matters
I used AI tools to help draft and edit this post. I checked the facts and the wording, and the original lives at geekindata.com . The diagrams are on that page. Two store planes; one product API Key takeaways Split app-owned backend state from Foundry platform stores before you argue Cosmos versus Azure SQL. Sample RAG and chat diagrams often default history to Cosmos; treat that as tutorial gravity, not a product mandate. Prefer Cosmos when the payload is a flexible document bag with little relational joining. Prefer Azure SQL + EF Core when app-owned records must join cleanly behind a stable…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/geekindata/foundry-agent-webapps-cosmos-or-azure-sql-for-backend-state-and-when-kj1

## Related notes
- [[2026-09-07-migration-diary-fail-closed-on-agent-json-before-you-leave-the-paid-model]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-10-04-replacing-azure-data-studio-8-sql-clients-priced-for-a-5-dev-team]]
- [[2026-10-28-python-google-sheets-on-autopilot-why-your-script-dies-after-7-days-and-4-more-errors]]
- [[2026-10-27-ai-agents-can-run-sql-now-where-should-database-teams-draw-the-line]]
- [[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]

---
title: From SQL to a filterable dashboard with Redash MCP Pilot
date: '2026-12-09'
source: https://dev.to/fenju_fu/from-sql-to-a-filterable-dashboard-with-redash-mcp-pilot-5gb2
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
status: unread
---

> **TL;DR:** “Can you add daily signups to the growth dashboard before the meeting? Keep the existing date filter.” The SQL might take five minutes. The handoff is where things can go wrong. The query has one set of date parameters,…

## What’s new and why it matters
“Can you add daily signups to the growth dashboard before the meeting? Keep the existing date filter.” The SQL might take five minutes. The handoff is where things can go wrong. The query has one set of date parameters, the dashboard has another, and saving the chart says little about whether the two are connected. Redash MCP Pilot exposes 40 tools over MCP Streamable HTTP. A client can inspect a data source, run a query, add a visualization, and read the saved dashboard configuration. Here is a signup trend example that shows where each check belongs. Run the query before building the chart S…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/fenju_fu/from-sql-to-a-filterable-dashboard-with-redash-mcp-pilot-5gb2

## Related notes
- [[2026-11-09-sql-where-vs-having-differences-execution-order-and-when-to-use-each-tested-examples]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-08-12-sql-ctes-how-to-build-a-query-in-steps-you-can-check]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]

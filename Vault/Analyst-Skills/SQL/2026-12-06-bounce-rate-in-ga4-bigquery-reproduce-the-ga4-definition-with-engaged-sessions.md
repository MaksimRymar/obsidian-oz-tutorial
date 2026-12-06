---
title: 'Bounce rate in GA4 BigQuery: reproduce the GA4 definition with engaged sessions'
date: '2026-12-06'
source: https://dev.to/logicalweb/bounce-rate-in-ga4-bigquery-reproduce-the-ga4-definition-with-engaged-sessions-1bpa
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-09-28-group-by-aggregate-functions-explained-the-where-vs-having-mistake-almost-everyone-makes]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-04-27-archery-cli-a-psql-style-cli-for-archery-query-databases-from-terminal-or-ai-agents]]'
- '[[2026-08-22-kafka-streams-dsl-deep-dive-kstreamktable-joins-windowed-aggregates-interactive-queries]]'
status: unread
---

> **TL;DR:** GA4's bounce rate is not Universal Analytics' bounce rate. UA counted single-page sessions. GA4 counts sessions that were not engaged — where engaged means the session lasted over 10 seconds, had a conversion, or had at…

## What’s new and why it matters
GA4's bounce rate is not Universal Analytics' bounce rate. UA counted single-page sessions. GA4 counts sessions that were not engaged — where engaged means the session lasted over 10 seconds, had a conversion, or had at least two page/screen views. A visitor who reads one article for three minutes and leaves "bounced" in UA and did not bounce in GA4. So if you're reproducing the GA4 number in BigQuery (for a dashboard, a join, a stakeholder who wants it by landing page), counting page_views per session gives you the wrong metric with the right name. Here's the right way, plus the two variants…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/logicalweb/bounce-rate-in-ga4-bigquery-reproduce-the-ga4-definition-with-engaged-sessions-1bpa

## Related notes
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-09-28-group-by-aggregate-functions-explained-the-where-vs-having-mistake-almost-everyone-makes]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-04-27-archery-cli-a-psql-style-cli-for-archery-query-databases-from-terminal-or-ai-agents]]
- [[2026-08-22-kafka-streams-dsl-deep-dive-kstreamktable-joins-windowed-aggregates-interactive-queries]]

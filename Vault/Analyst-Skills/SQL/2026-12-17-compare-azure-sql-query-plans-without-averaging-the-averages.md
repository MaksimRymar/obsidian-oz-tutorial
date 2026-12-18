---
title: Compare Azure SQL query plans without averaging the averages
date: '2026-12-17'
source: https://dev.to/rana_usman_e7fc15b77fdd9d/compare-azure-sql-query-plans-without-averaging-the-averages-45pi
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-11-15-sql-server-query-store-a-practical-beginners-guide]]'
- '[[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]'
- '[[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]'
- '[[2026-04-27-sql-group-by-having-the-beginners-guide-to-summarizing-data-like-a-pro]]'
- '[[2026-06-24-semantic-search-with-postgresql-pragmatism-beats-hype---most-of-the-time]]'
- '[[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]'
status: unread
---

> **TL;DR:** An application gets slower after a release, and Query Store shows two plans for the same query. Before forcing the older plan, I would compare how many times each version ran and weight the duration by those execution co…

## What’s new and why it matters
An application gets slower after a release, and Query Store shows two plans for the same query. Before forcing the older plan, I would compare how many times each version ran and weight the duration by those execution counts. A quiet interval can otherwise make a plan look worse than it was for most users. In this illustrative example, an Azure SQL Database query serves a product catalogue. The team has an incident window and the Query Store ID for the actual slow query. The goal is to determine whether a plan change is a plausible cause of the slowdown. Use one query ID and complete collectio…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/rana_usman_e7fc15b77fdd9d/compare-azure-sql-query-plans-without-averaging-the-averages-45pi

## Related notes
- [[2026-11-15-sql-server-query-store-a-practical-beginners-guide]]
- [[2026-09-09-still-writing-slow-sql-queries-10-ways-to-improve-performance]]
- [[2026-12-04-ora-01422-for-a-primary-key-lookup-your-plsql-parameter-has-the-same-name-as-the-column]]
- [[2026-04-27-sql-group-by-having-the-beginners-guide-to-summarizing-data-like-a-pro]]
- [[2026-06-24-semantic-search-with-postgresql-pragmatism-beats-hype---most-of-the-time]]
- [[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]

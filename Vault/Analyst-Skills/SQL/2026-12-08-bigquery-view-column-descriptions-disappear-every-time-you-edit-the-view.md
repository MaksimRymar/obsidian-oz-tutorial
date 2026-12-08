---
title: BigQuery view column descriptions disappear every time you edit the view
date: '2026-12-08'
source: https://dev.to/gyahury/bigquery-view-column-descriptions-disappear-every-time-you-edit-the-view-56e8
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]'
- '[[2026-04-21-sql-nulls-demystified-what-they-are-and-how-to-handle-them]]'
- '[[2026-10-28-sql-basics]]'
- '[[2026-05-01-i-built-a-vs-code-extension-to-debug-mysql-queries-step-by-step]]'
status: unread
---

> **TL;DR:** Hi, I'm gyahury, a data engineer who builds and runs data pipelines on BigQuery. When we rolled out BigQuery at work, I often shared processed views instead of exposing the raw tables directly. I add a description to eac…

## What’s new and why it matters
Hi, I'm gyahury, a data engineer who builds and runs data pipelines on BigQuery. When we rolled out BigQuery at work, I often shared processed views instead of exposing the raw tables directly. I add a description to each column in those views so people can understand what a column means without having to ask. Then one day, all of those descriptions were gone. In this post I'll go through the cases I tested to see when descriptions disappear, and the approach I use to keep them. 1. The problem: I only changed one condition Someone asked me to add a condition to one of the views we use internal…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gyahury/bigquery-view-column-descriptions-disappear-every-time-you-edit-the-view-56e8

## Related notes
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]
- [[2026-04-21-sql-nulls-demystified-what-they-are-and-how-to-handle-them]]
- [[2026-10-28-sql-basics]]
- [[2026-05-01-i-built-a-vs-code-extension-to-debug-mysql-queries-step-by-step]]

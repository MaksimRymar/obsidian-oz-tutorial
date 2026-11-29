---
title: Why Naive Cohort Survival Queries Hallucinate a 40% Risk Drop (Plus Landmarking
  in Python)
date: '2026-11-29'
source: https://dev.to/yotta-fish/why-naive-cohort-survival-queries-hallucinate-a-40-risk-drop-plus-landmarking-in-python-32ao
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-07-24-long-running-sql-queries-a-sample-exploration]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-06-10-day-10-of-100-days-of-clickhouse-what-makes-clickhouse-sql-different]]'
- '[[2026-04-21-sql-window-functions-and-ctes]]'
- '[[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]'
- '[[2026-05-20-learning-sql-as-if-you-built-it-yourself]]'
status: unread
---

> **TL;DR:** A few months ago, our clinical data engineering team almost popped champagne over an apparent breakthrough. We were building an observational intensive care pipeline, evaluating whether a specialized inpatient consult or…

## What’s new and why it matters
A few months ago, our clinical data engineering team almost popped champagne over an apparent breakthrough. We were building an observational intensive care pipeline, evaluating whether a specialized inpatient consult ordered during an ICU stay improved 28-day survival. We ran our initial cohort extraction query, joined the consult order tables against the patient stays, grouped the population into an "ever received" cohort versus an "unexposed" cohort, and computed a 2x2 contingency table. The numbers stopped everyone in their tracks: patients who received the consult showed an unadjusted rel…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yotta-fish/why-naive-cohort-survival-queries-hallucinate-a-40-risk-drop-plus-landmarking-in-python-32ao

## Related notes
- [[2026-07-24-long-running-sql-queries-a-sample-exploration]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-06-10-day-10-of-100-days-of-clickhouse-what-makes-clickhouse-sql-different]]
- [[2026-04-21-sql-window-functions-and-ctes]]
- [[2026-10-27-sql-not-in-vs-not-exists-handling-null-values-safely]]
- [[2026-05-20-learning-sql-as-if-you-built-it-yourself]]

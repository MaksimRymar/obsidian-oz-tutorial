---
title: 'From EHR Export to Warehouse: What to Load First'
date: '2026-12-18'
source: https://dev.to/valmorgan/from-ehr-export-to-warehouse-what-to-load-first-ekn
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-29-it-passed-every-constraint-it-was-still-wrong]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-11-10-oracle-developer-tools-one-workspace-for-sql-diagrams-and-charts]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
status: unread
---

> **TL;DR:** If you have been asked to "put the EHR data in a warehouse", the temptation is to copy every table and sort it out later. I would not. After working with health data pipelines, my advice is to start narrow, load the enti…

## What’s new and why it matters
If you have been asked to "put the EHR data in a warehouse", the temptation is to copy every table and sort it out later. I would not. After working with health data pipelines, my advice is to start narrow, load the entities that everything else joins to, and prove the pipeline with one real question. Start with the question Pick a business question you can verify, for example: "How many patients with diabetes had an HbA1c result in the last 12 months?" It forces you to load patients, diagnoses, and lab results, and nothing else. It also gives you a number a clinician can sanity check. Load or…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/valmorgan/from-ehr-export-to-warehouse-what-to-load-first-ekn

## Related notes
- [[2026-10-29-it-passed-every-constraint-it-was-still-wrong]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-11-10-oracle-developer-tools-one-workspace-for-sql-diagrams-and-charts]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]

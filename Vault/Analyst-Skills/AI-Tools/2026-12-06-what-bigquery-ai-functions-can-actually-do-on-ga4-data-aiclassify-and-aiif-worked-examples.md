---
title: 'What BigQuery AI functions can actually do on GA4 data: AI.CLASSIFY and AI.IF
  worked examples'
date: '2026-12-06'
source: https://dev.to/logicalweb/what-bigquery-ai-functions-can-actually-do-on-ga4-data-aiclassify-and-aiif-worked-examples-51c5
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]'
- '[[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]'
- '[[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]'
- '[[2026-08-27-partitioning-clustering-and-bi-engine-measuring-what-each-one-saves-in-bigquery]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
status: unread
---

> **TL;DR:** BigQuery now has AI functions you call from SQL — AI.GENERATE , AI.CLASSIFY , AI.IF , AI.SCORE , embeddings, forecasting — no Python, no pipeline, no exporting text to some other service. The demos usually show toy examp…

## What’s new and why it matters
BigQuery now has AI functions you call from SQL — AI.GENERATE , AI.CLASSIFY , AI.IF , AI.SCORE , embeddings, forecasting — no Python, no pipeline, no exporting text to some other service. The demos usually show toy examples. The useful question is narrower: what do these do on the data analysts actually have, like the GA4 BigQuery export? Two patterns cover most of the real work: classifying text into labels you define in plain language ( AI.CLASSIFY ), and filtering rows by meaning instead of keywords ( AI.IF ). Both examples below are from templates I run in production-shaped work; the two q…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/logicalweb/what-bigquery-ai-functions-can-actually-do-on-ga4-data-aiclassify-and-aiif-worked-examples-51c5

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]
- [[2026-11-13-a-full-table-scan-isnt-always-a-mistake]]
- [[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]
- [[2026-08-27-partitioning-clustering-and-bi-engine-measuring-what-each-one-saves-in-bigquery]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]

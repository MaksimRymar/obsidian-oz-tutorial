---
title: No Foreign Keys. No Documentation. Good Luck Finding the Right JOIN.
date: '2026-12-06'
source: https://dev.to/arisyndata/no-foreign-keys-no-documentation-good-luck-finding-the-right-join-li5
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-20-from-schema-hunting-to-relationship-aware-joins-a-better-dbt-workflow-in-vs-code]]'
- '[[2026-09-09-sql-joins]]'
- '[[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-11-25-how-relationship-lineage-inheritance-works-across-dbt-models]]'
- '[[2026-09-02-deriving-data-quality-rules-from-the-schema-what-the-metadata-already-knows]]'
status: unread
---

> **TL;DR:** Four practical checks for discovering database relationships before building your next dbt model. You inherit a database with hundreds of tables. Foreign keys are missing. Documentation is outdated. The person who design…

## What’s new and why it matters
Four practical checks for discovering database relationships before building your next dbt model. You inherit a database with hundreds of tables. Foreign keys are missing. Documentation is outdated. The person who designed the schema left two years ago. Your task sounds simple: build a new data model. But before writing the SQL, you need to figure out how everything connects. If you've ever worked with a legacy database, you probably know this feeling. Here are four checks that can make the process a little less painful. 1. Stop Relying on Column Names Consider these three columns: orders . bu…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/arisyndata/no-foreign-keys-no-documentation-good-luck-finding-the-right-join-li5

## Related notes
- [[2026-11-20-from-schema-hunting-to-relationship-aware-joins-a-better-dbt-workflow-in-vs-code]]
- [[2026-09-09-sql-joins]]
- [[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-11-25-how-relationship-lineage-inheritance-works-across-dbt-models]]
- [[2026-09-02-deriving-data-quality-rules-from-the-schema-what-the-metadata-already-knows]]

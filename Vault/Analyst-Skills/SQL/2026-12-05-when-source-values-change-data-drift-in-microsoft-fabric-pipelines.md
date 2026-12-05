---
title: 'When source values change: data drift in Microsoft Fabric pipelines'
date: '2026-12-05'
source: https://dev.to/beau_greiner_a6e365fa906a/when-source-values-change-data-drift-in-microsoft-fabric-pipelines-513g
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tableau'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
status: unread
---

> **TL;DR:** Your Microsoft Fabric pipeline has run green for six months. Nobody deployed a change. Then finance asks why North America no longer adds up. Upstream, a source team made a reasonable update. "United States" split into "…

## What’s new and why it matters
Your Microsoft Fabric pipeline has run green for six months. Nobody deployed a change. Then finance asks why North America no longer adds up. Upstream, a source team made a reasonable update. "United States" split into "Western US" and "Eastern US" . They did not alert downstream teams, because nothing broke on their side. Nothing broke on your side either. Every activity reported succeeded. That is how value-level data drift hides inside a green pipeline. Schema drift vs. data drift in Fabric Upstream changes fall into two very different buckets. Change Example What your pipeline usually does…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/beau_greiner_a6e365fa906a/when-source-values-change-data-drift-in-microsoft-fabric-pipelines-513g

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-10-06-i-scanned-1152-dbt-models-for-joins-that-inflate-sum-here-is-what-i-found]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-11-27-soft-delete-vs-archive-table-which-one-keeps-your-foreign-keys-working]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]

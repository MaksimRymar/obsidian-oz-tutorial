---
title: '10 Reviews, 82 Classifier Calls: Where to Put the SQL JOIN in dbt'
date: '2026-12-24'
source: https://dev.to/arisyn/10-reviews-82-classifier-calls-where-to-put-the-sql-join-in-dbt-2okk
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-22-why-sql-counts-one-task-when-your-project-has-none]]'
- '[[2026-11-27-natural-key-vs-surrogate-key-which-one-should-a-foreign-key-reference]]'
- '[[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
status: unread
---

> **TL;DR:** A merchandiser adds a tag to a suitcase. Should that trigger a fresh sentiment analysis of every review the suitcase has ever received? For a classifier that only reads the review text, I'd expect zero new calls . That's…

## What’s new and why it matters
A merchandiser adds a tag to a suitcase. Should that trigger a fresh sentiment analysis of every review the suitcase has ever received? For a classifier that only reads the review text, I'd expect zero new calls . That's a useful acceptance test for a dbt pull request. Let's start with a smaller puzzle. I joined 10 reviews to product tags and counted 82 calls to a stand-in classifier. Every row in the report was supposed to be there. I kept all 82 and got the call count down to 10. You can reproduce that part with Python 3 and SQLite. Then we'll use the same idea in an incremental dbt model on…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/arisyn/10-reviews-82-classifier-calls-where-to-put-the-sql-join-in-dbt-2okk

## Related notes
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-22-why-sql-counts-one-task-when-your-project-has-none]]
- [[2026-11-27-natural-key-vs-surrogate-key-which-one-should-a-foreign-key-reference]]
- [[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]

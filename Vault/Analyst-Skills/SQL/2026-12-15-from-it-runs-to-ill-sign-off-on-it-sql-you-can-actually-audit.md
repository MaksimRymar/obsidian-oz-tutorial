---
title: 'From “It Runs” to “I’ll Sign Off on It”: SQL You Can Actually Audit'
date: '2026-12-15'
source: https://dev.to/esproc_spl/from-it-runs-to-ill-sign-off-on-it-sql-you-can-actually-audit-29ng
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-15-ai-written-sql-fast-sure-but-would-you-trust-that-lump]]'
- '[[2026-07-22-when-to-trust-ai-generated-sql-and-when-not-to]]'
- '[[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]'
status: unread
---

> **TL;DR:** What are you signing? Now that AI can write SQL directly, the barrier to writing it has dropped a lot. Describe a requirement, and in a few minutes, you have code that runs. But the scrutiny hasn’t kept pace, and the rev…

## What’s new and why it matters
What are you signing? Now that AI can write SQL directly, the barrier to writing it has dropped a lot. Describe a requirement, and in a few minutes, you have code that runs. But the scrutiny hasn’t kept pace, and the review time hasn’t shrunk. To change a rule, the SQL runs a few dozen lines, the reviewer approves it, and it merges and deploys. Two weeks later a report doesn’t reconcile, and only then would anyone go back to the code. Trace it far enough and the error is often a single line. To find that one line, you read the whole thing again. Nobody was careless. Everyone read the code, and…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/esproc_spl/from-it-runs-to-ill-sign-off-on-it-sql-you-can-actually-audit-29ng

## Related notes
- [[2026-12-15-ai-written-sql-fast-sure-but-would-you-trust-that-lump]]
- [[2026-07-22-when-to-trust-ai-generated-sql-and-when-not-to]]
- [[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-11-23-sql-group-by-and-having-find-your-top-customers-and-3000-key-accounts-in-eight-rows-of-orders]]

---
title: 'First PR: Prove Your OFFSET Pagination Has a Unique Sort Key'
date: '2026-12-09'
source: https://dev.to/gitgo_5662/first-pr-prove-your-offset-pagination-has-a-unique-sort-key-198l
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]'
- '[[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]'
- '[[2026-12-06-how-to-find-and-remove-duplicate-rows-in-sql-server]]'
- '[[2026-12-08-the-page-boundary-workshop-where-offset-loses-a-row]]'
- '[[2026-12-09-page-5000-is-not-5000-rows-hand-checking-the-work-behind-a-deep-offset]]'
- '[[2026-12-08-filter-before-or-after-limit-a-worked-pagination-test-for-the-hoist-refactor]]'
status: unread
---

> **TL;DR:** Your first paginated endpoint can pass a test and still have ambiguous page boundaries. A non-unique sort under LIMIT/OFFSET is a risk, not a diagnosis. This review gives you a hand-checkable test before you open the PR.…

## What’s new and why it matters
Your first paginated endpoint can pass a test and still have ambiguous page boundaries. A non-unique sort under LIMIT/OFFSET is a risk, not a diagnosis. This review gives you a hand-checkable test before you open the PR. The fact to anchor on PostgreSQL's v18 LIMIT/OFFSET page recommends ordering LIMIT results uniquely so page boundaries are predictable, and says to combine a tied sort column with a unique key ( source ). The same page notes that OFFSET still requires the server to compute skipped rows, and that these ordering rules assume a given set of rows. That is the scope: unique orderin…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gitgo_5662/first-pr-prove-your-offset-pagination-has-a-unique-sort-key-198l

## Related notes
- [[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]
- [[2026-12-07-a-tiebreaker-is-not-a-cursor-four-myths-about-unique-order-by]]
- [[2026-12-06-how-to-find-and-remove-duplicate-rows-in-sql-server]]
- [[2026-12-08-the-page-boundary-workshop-where-offset-loses-a-row]]
- [[2026-12-09-page-5000-is-not-5000-rows-hand-checking-the-work-behind-a-deep-offset]]
- [[2026-12-08-filter-before-or-after-limit-a-worked-pagination-test-for-the-hoist-refactor]]

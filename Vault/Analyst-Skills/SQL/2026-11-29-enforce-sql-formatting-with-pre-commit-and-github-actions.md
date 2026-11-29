---
title: Enforce SQL Formatting with pre-commit and GitHub Actions
date: '2026-11-29'
source: https://dev.to/andrewll/enforce-sql-formatting-with-pre-commit-and-github-actions-1ehp
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-11-15-the-one-line-sql-query-that-broke-code-review]]'
- '[[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-10-04-replacing-azure-data-studio-8-sql-clients-priced-for-a-5-dev-team]]'
status: unread
---

> **TL;DR:** SQL style drift rarely comes from one bad decision. It comes from a hundred small ones: one developer's editor inserts two spaces after SELECT , another aligns joins differently, and a third commits a query that was form…

## What’s new and why it matters
SQL style drift rarely comes from one bad decision. It comes from a hundred small ones: one developer's editor inserts two spaces after SELECT , another aligns joins differently, and a third commits a query that was formatted by a tool nobody else has installed. The pull request then contains a mix of logic changes and whitespace churn, and reviewers spend their attention on spacing instead of correctness. Format-on-save is a personal setting, not a team policy. The reliable fix is to run the same formatter with the same configuration at two shared points: before each commit, and on every pull…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/andrewll/enforce-sql-formatting-with-pre-commit-and-github-actions-1ehp

## Related notes
- [[2026-11-21-sql-formatting-rules-that-make-code-review-painless]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-11-15-the-one-line-sql-query-that-broke-code-review]]
- [[2026-09-27-how-to-optimize-a-database-one-step-at-a-time]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-10-04-replacing-azure-data-studio-8-sql-clients-priced-for-a-5-dev-team]]

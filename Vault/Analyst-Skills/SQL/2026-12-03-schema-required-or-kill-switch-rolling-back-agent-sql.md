---
title: 'Schema-Required or Kill Switch: Rolling Back Agent SQL'
date: '2026-12-03'
source: https://dev.to/dataio_4921/schema-required-or-kill-switch-rolling-back-agent-sql-5c1a
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-09-25-a-flake-freeze-may-emit-inconclusive-it-may-not-mint-a-pass]]'
- '[[2026-08-18-a-generated-sql-query-got-faster-by-returning-fewer-rows-test-that-before-you-merge-it]]'
- '[[2026-09-07-workshop-validate-tool-results-before-they-enter-agent-memory-in-75-minutes]]'
- '[[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]'
- '[[2026-11-09-let-the-model-propose-let-the-corpus-reject-a-change-budget-loop-for-messy-repos]]'
status: unread
---

> **TL;DR:** Illustrative scenario, not a real incident. A team ships JSON policy gating agent SQL, then loosens a row limit in review. Later nobody can reconstruct which version approved it. Position A: require rollback fields Decla…

## What’s new and why it matters
Illustrative scenario, not a real incident. A team ships JSON policy gating agent SQL, then loosens a row limit in review. Later nobody can reconstruct which version approved it. Position A: require rollback fields Declaring a property does not make it mandatory; the required list does. additionalProperties: false rejects extra names in that subschema. JSON Schema object reference Require version, rollback owner, approver and row limit. The first three are strings. The limit must be an integer with a positive bound; integer-only does not enforce positivity. Close the object to other names. Pos…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dataio_4921/schema-required-or-kill-switch-rolling-back-agent-sql-5c1a

## Related notes
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-09-25-a-flake-freeze-may-emit-inconclusive-it-may-not-mint-a-pass]]
- [[2026-08-18-a-generated-sql-query-got-faster-by-returning-fewer-rows-test-that-before-you-merge-it]]
- [[2026-09-07-workshop-validate-tool-results-before-they-enter-agent-memory-in-75-minutes]]
- [[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]
- [[2026-11-09-let-the-model-propose-let-the-corpus-reject-a-change-budget-loop-for-messy-repos]]

---
title: 'Stop writing GA4 BigQuery SQL by hand: a Claude Code workflow that drafts,
  dry-runs, and fixes queries'
date: '2026-12-06'
source: https://dev.to/logicalweb/stop-writing-ga4-bigquery-sql-by-hand-a-claude-code-workflow-that-drafts-dry-runs-and-fixes-46ap
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-07-22-when-to-trust-ai-generated-sql-and-when-not-to]]'
- '[[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]'
- '[[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]'
- '[[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]'
status: unread
---

> **TL;DR:** Most GA4 BigQuery queries are not hard. They're tedious : the same UNNEST(event_params) , the same _TABLE_SUFFIX range, the same session-ID construction, typed out for the fortieth time with one column changed. That's ex…

## What’s new and why it matters
Most GA4 BigQuery queries are not hard. They're tedious : the same UNNEST(event_params) , the same _TABLE_SUFFIX range, the same session-ID construction, typed out for the fortieth time with one column changed. That's exactly the kind of work a coding agent is good at — if you give it the right shape of request and verify what comes back. This is the workflow I use with Claude Code for client GA4 analysis: describe the question, get SQL, verify it in two cheap steps, then run it. The point is not "AI writes SQL so you don't have to understand it." The point is that drafting is the slow part, a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/logicalweb/stop-writing-ga4-bigquery-sql-by-hand-a-claude-code-workflow-that-drafts-dry-runs-and-fixes-46ap

## Related notes
- [[2026-07-22-when-to-trust-ai-generated-sql-and-when-not-to]]
- [[2026-08-11-the-text-to-sql-demo-takes-an-afternoon-the-other-90-is-why-you-should-buy-it]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-06-10-sql-for-data-analysis-the-10-query-patterns-that-matter]]
- [[2026-10-15-free-draft-volume-or-paid-first-passes-a-debate-for-agent-sql-budgets]]
- [[2026-06-28-how-to-generate-a-sql-schema-from-a-csv-file-without-hand-writing-every-column-type]]

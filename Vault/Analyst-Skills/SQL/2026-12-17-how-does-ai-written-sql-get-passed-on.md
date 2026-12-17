---
title: How Does AI-Written SQL Get Passed On?
date: '2026-12-17'
source: https://dev.to/esproc_spl/how-does-ai-written-sql-get-passed-on-18jo
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-12-06-stop-writing-ga4-bigquery-sql-by-hand-a-claude-code-workflow-that-drafts-dry-runs-and-fixes-queries]]'
- '[[2026-12-11-ai-written-sql-a-compilable-spec-breaks-the-hallucination]]'
- '[[2026-12-15-ai-written-sql-fast-sure-but-would-you-trust-that-lump]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-11-18-merge-sort-explained-with-simple-python-examples]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
status: unread
---

> **TL;DR:** AI writes SQL fast, but debugging and confirming it is no fun. And once you finally get it right, how does that code get passed on? Hand it over three months later and the chat history is long gone; all that is left is a…

## What’s new and why it matters
AI writes SQL fast, but debugging and confirming it is no fun. And once you finally get it right, how does that code get passed on? Hand it over three months later and the chat history is long gone; all that is left is a lump of SQL nobody dares to touch. The longer it sits, the fewer people will touch it, until someone throws it away and starts over. Even if the chat history survives, digging the logic out of it takes effort. You finally work it out, change something, ask AI to regenerate, and it spits out a brand-new statement; now everything has to be debugged and confirmed again, which sav…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/esproc_spl/how-does-ai-written-sql-get-passed-on-18jo

## Related notes
- [[2026-12-06-stop-writing-ga4-bigquery-sql-by-hand-a-claude-code-workflow-that-drafts-dry-runs-and-fixes-queries]]
- [[2026-12-11-ai-written-sql-a-compilable-spec-breaks-the-hallucination]]
- [[2026-12-15-ai-written-sql-fast-sure-but-would-you-trust-that-lump]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-11-18-merge-sort-explained-with-simple-python-examples]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]

---
title: xmin Says Who Wrote the Row. updated_at Says When. On 88% of This Ledger They
  Disagree.
date: '2026-12-15'
source: https://dev.to/soccerdream_ai/xmin-says-who-wrote-the-row-updatedat-says-when-on-88-of-this-ledger-they-disagree-jfc
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]'
- '[[2026-10-13-snowflake-sql-patterns-for-revenue-reporting]]'
status: unread
---

> **TL;DR:** Every audit I have written so far treated updated_at as a clock. It is not one. It is a value the application chose to write. PostgreSQL keeps its own record of who last wrote each row version, in the system column xmin…

## What’s new and why it matters
Every audit I have written so far treated updated_at as a clock. It is not one. It is a value the application chose to write. PostgreSQL keeps its own record of who last wrote each row version, in the system column xmin , and on this ledger the two records disagree at scale. I checked the live ai_predictions table on 2026-12-15 at 13:06:53 CST: 54,916 rows, 54,692 already settled, 30,730 hits. Only 318 distinct xmin values own the current version of those 54,916 rows. Three of those transactions own 48,437 row versions — 88.20% of the table. One transaction alone owns 36,304 rows whose updated…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/soccerdream_ai/xmin-says-who-wrote-the-row-updatedat-says-when-on-88-of-this-ledger-they-disagree-jfc

## Related notes
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-10-25-pagination-that-skips-rows-is-an-off-by-one-in-the-data-model]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-11-29-get-data-out-of-a-sql-dump-without-restoring-it]]
- [[2026-10-13-snowflake-sql-patterns-for-revenue-reporting]]

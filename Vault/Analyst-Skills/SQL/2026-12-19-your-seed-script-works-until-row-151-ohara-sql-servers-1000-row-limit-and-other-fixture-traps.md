---
title: 'Your seed script works until row 151: O''Hara, SQL Server''s 1,000-row limit
  and other fixture traps'
date: '2026-12-19'
source: https://dev.to/dealerstealer/your-seed-script-works-until-row-151-ohara-sql-servers-1000-row-limit-and-other-fixture-traps-1dmh
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-05-20-learning-sql-as-if-you-built-it-yourself]]'
- '[[2026-10-17-i-added-a-fourth-shard-in-python-and-75-of-the-keys-moved]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
status: unread
---

> **TL;DR:** Seed scripts are the code nobody reviews. They run once on your laptop, then in CI, then one day they fail on a fresh database and someone loses an afternoon blaming Postgres. We generate a lot of fake test data, and thi…

## What’s new and why it matters
Seed scripts are the code nobody reviews. They run once on your laptop, then in CI, then one day they fail on a fresh database and someone loses an afternoon blaming Postgres. We generate a lot of fake test data, and this week we added SQL output to our generator. To test it, we produced the same 1,200 fake people (Irish locale, seed 42) for four databases and loaded them. Here is what came up, with the numbers from that run. Trap 1: the apostrophe at row 151 The naive seed script everyone has written at least once: for r in rows : db . execute ( "INSERT INTO p VALUES ('%s', '%s')" % ( r [ "fi…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dealerstealer/your-seed-script-works-until-row-151-ohara-sql-servers-1000-row-limit-and-other-fixture-traps-1dmh

## Related notes
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-05-20-learning-sql-as-if-you-built-it-yourself]]
- [[2026-10-17-i-added-a-fourth-shard-in-python-and-75-of-the-keys-moved]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]

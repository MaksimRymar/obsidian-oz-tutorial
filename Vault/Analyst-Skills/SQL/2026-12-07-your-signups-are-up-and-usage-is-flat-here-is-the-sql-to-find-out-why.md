---
title: Your signups are up and usage is flat. Here is the SQL to find out why
date: '2026-12-07'
source: https://dev.to/arjan_chaudhary_1998cb8bc/your-signups-are-up-and-usage-is-flat-here-is-the-sql-to-find-out-why-1mf4
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-04-27-sql-group-by-having-the-beginners-guide-to-summarizing-data-like-a-pro]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
status: unread
---

> **TL;DR:** The dashboard says signups are up 40% this month. Activation is flat. Paid conversion went down. Before you redesign onboarding, check whether those signups were customers at all. Fake signups do more than cost you free…

## What’s new and why it matters
The dashboard says signups are up 40% this month. Activation is flat. Paid conversion went down. Before you redesign onboarding, check whether those signups were customers at all. Fake signups do more than cost you free trials. They make every metric built on signups wrong. And "we validate emails" does not rule them out: a fresh Gmail address is perfectly valid. What fake signups do to your numbers Say 2,000 visitors give you 80 signups, and 12 of them pay. Now say 20 of those signups are fake. Metric As reported Without the 20 fake signups Signups 80 60 Visitor to signup 4% 3% Signup to paid…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/arjan_chaudhary_1998cb8bc/your-signups-are-up-and-usage-is-flat-here-is-the-sql-to-find-out-why-1mf4

## Related notes
- [[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-04-27-sql-group-by-having-the-beginners-guide-to-summarizing-data-like-a-pro]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]

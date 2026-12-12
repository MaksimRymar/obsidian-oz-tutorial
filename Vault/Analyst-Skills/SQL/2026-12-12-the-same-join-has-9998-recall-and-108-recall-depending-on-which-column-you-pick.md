---
title: The Same Join Has 99.98% Recall and 1.08% Recall, Depending on Which Column
  You Pick
date: '2026-12-12'
source: https://dev.to/soccerdream_ai/the-same-join-has-9998-recall-and-108-recall-depending-on-which-column-you-pick-o00
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
related:
- '[[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
status: unread
---

> **TL;DR:** Two tables in this database describe the same 80,000 football clubs. I joined them on a team name, twice, changing one thing. The first attempt matched 716 rows. The second matched 80,209. The join condition was identica…

## What’s new and why it matters
Two tables in this database describe the same 80,000 football clubs. I joined them on a team name, twice, changing one thing. The first attempt matched 716 rows. The second matched 80,209. The join condition was identical. No fuzzy matching was added. Both were plain equality. The only difference was which column I treated as the team's name. That is a measurement of a failure mode that corrupts every downstream join and every "canonical record" claim in a system storing identity as text. Four tables claim to know what a club is called Eleven places in the schema can hold a team name. Four mat…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/soccerdream_ai/the-same-join-has-9998-recall-and-108-recall-depending-on-which-column-you-pick-o00

## Related notes
- [[2026-09-29-sql-joins-how-to-combine-tables-the-right-way]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]

---
title: 'List vs Set in Python: the 7,257x number is not a constant'
date: '2026-12-08'
source: https://dev.to/shipstackai/list-vs-set-in-python-the-7257x-number-is-not-a-constant-2hjd
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-17-i-added-a-fourth-shard-in-python-and-75-of-the-keys-moved]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-09-07-bloom-filters-for-data-engineers-cheap-membership-tests]]'
- '[[2026-11-20-data-science-in-nepal-tried-in-30-minutes-on-real-nepal-data]]'
- '[[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]'
- '[[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]'
status: unread
---

> **TL;DR:** The Short says one lookup on a list took 758.2 microseconds, one lookup on a set took 0.10 microseconds, and that is 7,257x. Those numbers are real. But the ratio is not a property of lists and sets. It is a property of…

## What’s new and why it matters
The Short says one lookup on a list took 758.2 microseconds, one lookup on a set took 0.10 microseconds, and that is 7,257x. Those numbers are real. But the ratio is not a property of lists and sets. It is a property of that list, at that size, with that key. I re-ran the comparison at four sizes to show what the 7,257x actually depends on. The measurement Membership test, x in container , where x is not in the container (worst case: the list has to scan everything). Best of several thousand repetitions, Python 3.10: n list set ratio 100 0.476 us 0.053 us 9x 1,000 4.253 us 0.051 us 84x 10,000…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/shipstackai/list-vs-set-in-python-the-7257x-number-is-not-a-constant-2hjd

## Related notes
- [[2026-10-17-i-added-a-fourth-shard-in-python-and-75-of-the-keys-moved]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-09-07-bloom-filters-for-data-engineers-cheap-membership-tests]]
- [[2026-11-20-data-science-in-nepal-tried-in-30-minutes-on-real-nepal-data]]
- [[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]
- [[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]

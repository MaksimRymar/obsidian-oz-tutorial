---
title: We have no purchases table, so asking 'who is a customer' is a four-way OR
  over columns that a webhook sets
date: '2026-12-06'
source: https://dev.to/daniel_pertu/we-have-no-purchases-table-so-asking-who-is-a-customer-is-a-four-way-or-over-columns-that-a-4ipk
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-10-29-two-requests-one-rule-two-rows-fixing-the-insert-where-not-exists-race-in-postgresql]]'
- '[[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]'
- '[[2026-10-15-the-list-shows-two-numbers-so-the-query-digs-them-out-of-the-json-instead-of-loading-a-hundred-attempts]]'
status: unread
---

> **TL;DR:** On 5 December I changed who we ask for a public review. The old rule was "has this account ever paid". The new one is "bought a provider together with scores, or interview credits, or the Assessment Centre". A provider o…

## What’s new and why it matters
On 5 December I changed who we ask for a public review. The old rule was "has this account ever paid". The new one is "bought a provider together with scores, or interview credits, or the Assessment Centre". A provider on its own, or scores on their own, still counts as paying, but no longer earns the prompt. Writing that rule showed me something I had not looked at in a while: we have no table of purchases. Not for this. The only purchases table in the schema is for school discounts. Everything else a customer buys becomes a change to their user row, and "has this person paid" is something th…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/daniel_pertu/we-have-no-purchases-table-so-asking-who-is-a-customer-is-a-four-way-or-over-columns-that-a-4ipk

## Related notes
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-06-15-day-01-of-learning-data-engineering-step1-sql-joins-and-set-operators]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-10-29-two-requests-one-rule-two-rows-fixing-the-insert-where-not-exists-race-in-postgresql]]
- [[2026-09-09-when-one-query-isnt-enough-a-love-letter-to-ctes-and-subqueries-in-postgresql]]
- [[2026-10-15-the-list-shows-two-numbers-so-the-query-digs-them-out-of-the-json-instead-of-loading-a-hundred-attempts]]

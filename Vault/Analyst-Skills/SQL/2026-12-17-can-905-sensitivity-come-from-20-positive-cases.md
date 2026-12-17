---
title: Can 90.5% sensitivity come from 20 positive cases?
date: '2026-12-17'
source: https://dev.to/nanchuangresearch/can-905-sensitivity-come-from-20-positive-cases-566m
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tutorial'
related:
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
- '[[2026-11-19-how-we-tested-an-ai-classifier-on-marketplace-data-two-error-rates-not-one-accuracy-number]]'
- '[[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-10-20-sqlazy-find-strings-with-5-or-more-consecutive-alphabetical-letters]]'
status: unread
---

> **TL;DR:** No, if the paper reports a simple count. With 20 reference-positive participants, 18 true positives give 90% and 19 give 95%. A spreadsheet that rounds 0.905 * 20 to 18 has quietly changed the result. A useful check for…

## What’s new and why it matters
No, if the paper reports a simple count. With 20 reference-positive participants, 18 true positives give 90% and 19 give 95%. A spreadsheet that rounds 0.905 * 20 to 18 has quietly changed the result. A useful check for an AI-extracted row is to reverse the question: which whole counts could have produced the printed percentage? Work backwards from the rounding rule Assume a binary test at one threshold, one result per participant, and a percentage rounded half up to one decimal place. Use the number of reference-positive participants included in this analysis, not the total enrolled. For 90.5…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/nanchuangresearch/can-905-sensitivity-come-from-20-positive-cases-566m

## Related notes
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]
- [[2026-11-19-how-we-tested-an-ai-classifier-on-marketplace-data-two-error-rates-not-one-accuracy-number]]
- [[2026-10-31-modelling-gtus-4-backlog-detain-rule-in-15-lines-of-python]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-10-20-sqlazy-find-strings-with-5-or-more-consecutive-alphabetical-letters]]

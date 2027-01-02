---
title: 'Designing Care-Gap Campaign Metrics: From Call Events to Verified Closures'
date: '2027-01-02'
source: https://dev.to/qurhealth/designing-care-gap-campaign-metrics-from-call-events-to-verified-closures-3ke5
domain: SQL
relevance: 🟡
tags:
- '#sql'
- '#tool'
related:
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-30-your-left-join-is-secretly-an-inner-join-the-where-clause-trap]]'
- '[[2026-12-31-gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams]]'
- '[[2026-12-21-sql-server-index-tuning-in-2026-find-missing-unused-and-duplicate-indexes-without-breaking-production]]'
status: unread
---

> **TL;DR:** A data model and SQL queries for measuring outreach without counting bookings as closed gaps If an outreach dashboard reports every booked appointment as a closed care gap, it overstates what the campaign achieved. Accor…

## What’s new and why it matters
A data model and SQL queries for measuring outreach without counting bookings as closed gaps If an outreach dashboard reports every booked appointment as a closed care gap, it overstates what the campaign achieved. According to QurHealth , a gap closes only when the service is completed and documented. The voice agent helps the patient get to care; closure is verified later from EHR, lab or claims data. This article describes an illustrative analytics design for an AI voice agent for healthcare. The tables are a suggested model, not the schema of any particular product. Freeze the campaign pop…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/qurhealth/designing-care-gap-campaign-metrics-from-call-events-to-verified-closures-3ke5

## Related notes
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-30-your-left-join-is-secretly-an-inner-join-the-where-clause-trap]]
- [[2026-12-31-gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams]]
- [[2026-12-21-sql-server-index-tuning-in-2026-find-missing-unused-and-duplicate-indexes-without-breaking-production]]

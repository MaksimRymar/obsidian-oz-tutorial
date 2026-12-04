---
title: Checking a carrier's bill with a copy-on-write fork
date: '2026-12-04'
source: https://dev.to/laserdatainc/checking-a-carriers-bill-with-a-copy-on-write-fork-2lb0
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
- '[[2026-09-22-duckdb-on-the-apple-silicon-gpu-plain-sql-19-of-22-tpc-h-queries-on-the-macs-own-gpu-and-a-rule-that-says-never-slower]]'
- '[[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]'
- '[[2026-11-01-spark-is-lazy-and-that-one-fact-explains-most-beginner-confusion]]'
- '[[2026-11-14-look-up-a-trucking-carrier-by-usdot-or-mc-number-with-fmcsas-free-open-data-python-no-api-key]]'
status: unread
---

> **TL;DR:** Part of a short series on the features in the Delivery Desk demo , a parcel delivery desk run by agents on one durable log, built on Laser SDK . The first post, Killing agents in a delivery desk demo , covers crash and r…

## What’s new and why it matters
Part of a short series on the features in the Delivery Desk demo , a parcel delivery desk run by agents on one durable log, built on Laser SDK . The first post, Killing agents in a delivery desk demo , covers crash and resume. This one covers forks. The bill At the end of the day, the carrier sends a bill. With Overbilled invoice on, the bill charges for drops and kilometres the log does not show. In the demo run below, van-3 is billed for 11 drops and 47.0 km, and the log shows 9 drops and 41.0 km. The invoice agent waiting on the desk: van-3 billed for 11 drops and 47.0 km against 9 drops an…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/laserdatainc/checking-a-carriers-bill-with-a-copy-on-write-fork-2lb0

## Related notes
- [[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
- [[2026-09-22-duckdb-on-the-apple-silicon-gpu-plain-sql-19-of-22-tpc-h-queries-on-the-macs-own-gpu-and-a-rule-that-says-never-slower]]
- [[2026-10-11-your-first-sql-query-can-work-before-you-understand-it]]
- [[2026-11-01-spark-is-lazy-and-that-one-fact-explains-most-beginner-confusion]]
- [[2026-11-14-look-up-a-trucking-carrier-by-usdot-or-mc-number-with-fmcsas-free-open-data-python-no-api-key]]

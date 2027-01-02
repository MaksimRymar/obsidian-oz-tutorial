---
title: 'One Birth Time, Two UTC Instants: Reproducing DST and Solar-Time Boundaries
  with JPL DE440s'
date: '2027-01-02'
source: https://dev.to/ephemapi/one-birth-time-two-utc-instants-reproducing-dst-and-solar-time-boundaries-with-jpl-de440s-5fee
domain: Productivity
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#library'
- '#productivity'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]'
- '[[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]'
- '[[2026-12-16-portable-batch-inference-with-validated-inputs-3-records-for-candidate-scoring]]'
status: unread
---

> **TL;DR:** A New York birth record that says 2020-11-01 at 01:30 identifies two possible instants: 05:30 UTC and 06:30 UTC . A record saying 2020-03-08 at 02:30 identifies no valid local instant at all. Selecting a default UTC offs…

## What’s new and why it matters
A New York birth record that says 2020-11-01 at 01:30 identifies two possible instants: 05:30 UTC and 06:30 UTC . A record saying 2020-03-08 at 02:30 identifies no valid local instant at all. Selecting a default UTC offset before resolving that ambiguity can change every downstream angle while leaving the user's typed birthday untouched. This article walks through real outputs from an open 50-fixture boundary benchmark . The fixtures are synthetic, not customer records. They test astronomical calculations and explicit calendar conventions; they do not measure the validity of personal predictio…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ephemapi/one-birth-time-two-utc-instants-reproducing-dst-and-solar-time-boundaries-with-jpl-de440s-5fee

## Related notes
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]
- [[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]
- [[2026-12-16-portable-batch-inference-with-validated-inputs-3-records-for-candidate-scoring]]

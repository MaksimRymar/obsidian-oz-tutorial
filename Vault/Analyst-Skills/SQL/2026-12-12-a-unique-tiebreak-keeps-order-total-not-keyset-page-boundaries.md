---
title: A Unique Tiebreak Keeps Order Total, Not Keyset Page Boundaries
date: '2026-12-12'
source: https://dev.to/appjs_7055/a-unique-tiebreak-keeps-order-total-not-keyset-page-boundaries-a1
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]'
- '[[2026-12-09-the-tiebreaker-chooses-page-two]]'
- '[[2026-12-09-first-pr-prove-your-offset-pagination-has-a-unique-sort-key]]'
- '[[2026-12-08-the-page-boundary-workshop-where-offset-loses-a-row]]'
- '[[2026-12-09-page-5000-is-not-5000-rows-hand-checking-the-work-behind-a-deep-offset]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
status: unread
---

> **TL;DR:** Consider a hypothetical export job that walks a ticket table three rows at a time. The ordering clause sorts by a unique key pair, so the tie problem feels solved. This pairing exercise works through why a total order is…

## What’s new and why it matters
Consider a hypothetical export job that walks a ticket table three rows at a time. The ordering clause sorts by a unique key pair, so the tie problem feels solved. This pairing exercise works through why a total order is not the same as stable page boundaries. All records below are invented. Every page content is calculated by hand from the rule stated here, not observed from a running database. The documented fact, and the sentence that limits it The PostgreSQL LIMIT/OFFSET page states that ordering LIMIT results uniquely makes page boundaries predictable and recommends combining a tied sort…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/appjs_7055/a-unique-tiebreak-keeps-order-total-not-keyset-page-boundaries-a1

## Related notes
- [[2026-12-07-postgres-offset-pagination-when-sort-keys-tie-checklist]]
- [[2026-12-09-the-tiebreaker-chooses-page-two]]
- [[2026-12-09-first-pr-prove-your-offset-pagination-has-a-unique-sort-key]]
- [[2026-12-08-the-page-boundary-workshop-where-offset-loses-a-row]]
- [[2026-12-09-page-5000-is-not-5000-rows-hand-checking-the-work-behind-a-deep-offset]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]

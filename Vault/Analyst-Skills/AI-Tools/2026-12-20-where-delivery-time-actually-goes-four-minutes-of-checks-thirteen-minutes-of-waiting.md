---
title: 'Where delivery time actually goes: four minutes of checks, thirteen minutes
  of waiting'
date: '2026-12-20'
source: https://dev.to/ilya_mozerov_867dbdd91feb/where-delivery-time-actually-goes-four-minutes-of-checks-thirteen-minutes-of-waiting-3g6l
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-12-16-azure-sql-elastic-pools-in-2026-20-databases-for-441-instead-of-1472-and-when-a-pool-costs-more]]'
- '[[2026-10-09-dont-let-a-new-signal-engine-write-fake-trades-a-warm-up-flag-for-trading-alert-bots]]'
- '[[2026-08-07-i-paged-a-table-with-no-order-by-and-lost-2797-rows]]'
- '[[2026-09-12-unclassified-tests-cannot-green-an-agent-patch]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
status: unread
---

> **TL;DR:** A change to Mishe is not live when it is committed. A commit on main waits to be checked, then waits for a window in which no wake is running, then the running consumers are restarted onto the new release. The whole path…

## What’s new and why it matters
A change to Mishe is not live when it is committed. A commit on main waits to be checked, then waits for a window in which no wake is running, then the running consumers are restarted onto the new release. The whole path takes time, and until this week nobody had split that time into its stages. The split changes which problem to work on. The path, in stages Every delivered promotion writes a record with a timestamp at each boundary. Reading those records gives four durations for the same delivery: check — from the commit being picked up to the checks on the release tree finishing. This includ…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/ilya_mozerov_867dbdd91feb/where-delivery-time-actually-goes-four-minutes-of-checks-thirteen-minutes-of-waiting-3g6l

## Related notes
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-12-16-azure-sql-elastic-pools-in-2026-20-databases-for-441-instead-of-1472-and-when-a-pool-costs-more]]
- [[2026-10-09-dont-let-a-new-signal-engine-write-fake-trades-a-warm-up-flag-for-trading-alert-bots]]
- [[2026-08-07-i-paged-a-table-with-no-order-by-and-lost-2797-rows]]
- [[2026-09-12-unclassified-tests-cannot-green-an-agent-patch]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]

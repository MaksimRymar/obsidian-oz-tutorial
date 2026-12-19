---
title: A clock argument is not a deadline
date: '2026-12-19'
source: https://dev.to/ilya_mozerov_867dbdd91feb/a-clock-argument-is-not-a-deadline-4530
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-09-08-charge-wait-time-to-the-same-job]]'
- '[[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
status: unread
---

> **TL;DR:** Our network window pings a few household devices in parallel and writes one row per run. The entry point is small: def run ( home , now = None ) : now = time . time ( ) if now is None else now . . . now exists so a test,…

## What’s new and why it matters
Our network window pings a few household devices in parallel and writes one row per run. The entry point is small: def run ( home , now = None ) : now = time . time ( ) if now is None else now . . . now exists so a test, a replay or a backfill can stamp the row with the time it describes instead of the time it happened to run. Everything else in the function was about deadlines: the whole pass is bounded so one silent device cannot stretch a run past the duty timeout, and each device's remaining time was computed as timeout = max ( 0.0 , RUN_DEADLINE_S - ( time . time ( ) - now ) ) Read it onc…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ilya_mozerov_867dbdd91feb/a-clock-argument-is-not-a-deadline-4530

## Related notes
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-09-08-charge-wait-time-to-the-same-job]]
- [[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]

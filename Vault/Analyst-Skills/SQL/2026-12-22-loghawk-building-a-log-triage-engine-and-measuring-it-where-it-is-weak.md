---
title: 'LogHawk: building a log triage engine and measuring it where it is weak'
date: '2026-12-22'
source: https://dev.to/dwivedula_samrudh_e8cad8d/loghawk-building-a-log-triage-engine-and-measuring-it-where-it-is-weak-2k3d
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-06-15-my-sigma-scanner-cant-count-so-i-wrote-that-down-instead-of-faking-it]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-10-01-how-i-close-a-monthly-dataset-and-the-month-i-found-out-mine-had-been-lying]]'
status: unread
---

> **TL;DR:** Most of a SOC analyst's day is not hunting. It is triage: a queue of alerts and a decision about which one deserves the next twenty minutes. I built LogHawk to work that problem end to end. Real log files go in, ATT&CK-m…

## What’s new and why it matters
Most of a SOC analyst's day is not hunting. It is triage: a queue of alerts and a decision about which one deserves the next twenty minutes. I built LogHawk to work that problem end to end. Real log files go in, ATT&CK-mapped detections come out, alerts are scored into incidents, and each incident becomes a ticket an analyst can pick up. The pipeline is the easy part to describe. The part I actually want to write about is what happened when I measured it, including the numbers that stayed low and the two I had to stop quoting. The pipeline, in five steps Parse. Parsers for sshd, syslog, web ac…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/dwivedula_samrudh_e8cad8d/loghawk-building-a-log-triage-engine-and-measuring-it-where-it-is-weak-2k3d

## Related notes
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-06-15-my-sigma-scanner-cant-count-so-i-wrote-that-down-instead-of-faking-it]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-10-01-how-i-close-a-monthly-dataset-and-the-month-i-found-out-mine-had-been-lying]]

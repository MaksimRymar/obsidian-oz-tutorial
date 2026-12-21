---
title: Exploring 20 million drug reports
date: '2026-12-21'
source: https://dev.to/egor_kabantsov/exploring-20-million-drug-reports-2lfc
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
- '[[2026-10-04-my-automated-quality-check-passed-garbage-here-is-the-second-layer-i-added]]'
- '[[2026-12-19-sql-window-functions-explained-by-example]]'
- '[[2026-08-16-keep-a-ledger-of-model-failures-instead-of-trusting-the-release-notes]]'
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-10-07-when-my-house-price-model-hit-100-accuracy-i-should-have-been-worried]]'
status: unread
---

> **TL;DR:** The neural model was not the best method in my drug-report ranking experiment. On 41 newer drugs, a simple combination of drug class and similar indication text matched an average of 5.07 later reporting targets in its t…

## What’s new and why it matters
The neural model was not the best method in my drug-report ranking experiment. On 41 newer drugs, a simple combination of drug class and similar indication text matched an average of 5.07 later reporting targets in its top ten. The neural model matched 3.83. Choosing common reactions matched 3.59. That became one of the more useful results from building MediLense, an explorer over 20,690,874 FDA adverse-event reports. Another came from its assistant: a 2B student model passed 33 to 35 of 38 questions over three runs, compared with 36 each time for its larger teacher. Those are results about ra…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/egor_kabantsov/exploring-20-million-drug-reports-2lfc

## Related notes
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]
- [[2026-10-04-my-automated-quality-check-passed-garbage-here-is-the-second-layer-i-added]]
- [[2026-12-19-sql-window-functions-explained-by-example]]
- [[2026-08-16-keep-a-ledger-of-model-failures-instead-of-trusting-the-release-notes]]
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-10-07-when-my-house-price-model-hit-100-accuracy-i-should-have-been-worried]]

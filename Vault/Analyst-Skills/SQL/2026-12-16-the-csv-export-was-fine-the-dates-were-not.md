---
title: The CSV export was fine. The dates were not.
date: '2026-12-16'
source: https://dev.to/haksautomation/the-csv-export-was-fine-the-dates-were-not-12k7
domain: SQL
relevance: 🟡
tags:
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-11-stop-doing-it-manually-7-ai-automation-workflows-worth-building-this-weekend]]'
- '[[2026-10-15-see-every-google-ad-a-competitor-runs-from-just-their-domain-curl-python-n8n]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-10-26-messy-data-in-clean-records-out-recordscrub-a-data-cleaning-api]]'
- '[[2026-08-10-140-bugs-were-hiding-in-one-function-and-my-tests-couldnt-see-any-of-them]]'
- '[[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]'
status: unread
---

> **TL;DR:** I kept running into the same boring problem in small-business spreadsheets, and it was never the big stuff. It was the small inconsistencies that quietly break everything downstream. One order export would have dates lik…

## What’s new and why it matters
I kept running into the same boring problem in small-business spreadsheets, and it was never the big stuff. It was the small inconsistencies that quietly break everything downstream. One order export would have dates like 12/03/2026 , 2026-12-03 , and Dec 3 in the same column. Amounts showed up as $1,240.00 , 1,240 , and (75.00) for refunds. The same order appeared twice after a re-export. A few customer emails had typos that would only show up later as bounces. None of this is hard to fix once. The annoying part is fixing it every month, by hand, in a slightly different way each time. So I wr…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/haksautomation/the-csv-export-was-fine-the-dates-were-not-12k7

## Related notes
- [[2026-08-11-stop-doing-it-manually-7-ai-automation-workflows-worth-building-this-weekend]]
- [[2026-10-15-see-every-google-ad-a-competitor-runs-from-just-their-domain-curl-python-n8n]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-10-26-messy-data-in-clean-records-out-recordscrub-a-data-cleaning-api]]
- [[2026-08-10-140-bugs-were-hiding-in-one-function-and-my-tests-couldnt-see-any-of-them]]
- [[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]

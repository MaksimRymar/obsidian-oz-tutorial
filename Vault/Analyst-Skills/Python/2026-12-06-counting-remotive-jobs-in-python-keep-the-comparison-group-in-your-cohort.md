---
title: 'Counting Remotive jobs in Python: keep the comparison group in your cohort'
date: '2026-12-06'
source: https://dev.to/dataspryva/counting-remotive-jobs-in-python-keep-the-comparison-group-in-your-cohort-4n1f
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-10-23-your-creator-count-may-be-a-pagination-ceiling-in-disguise]]'
- '[[2026-09-09-construction-progress-images-metadata-archives-vs-lightweight-python-ocr-reports]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-07-29-python-part-2]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
status: unread
---

> **TL;DR:** Your Python and SQL chart can repeat the extraction rule back to you. You're about to put a co-occurrence percentage in a report, then notice skills=["python", "sql"] and skillMatch="all" in the input. That selection adm…

## What’s new and why it matters
Your Python and SQL chart can repeat the extraction rule back to you. You're about to put a co-occurrence percentage in a report, then notice skills=["python", "sql"] and skillMatch="all" in the input. That selection admits only jobs tagged with both skills. The percentage can confirm your request without measuring how common the combination is. Switching to any keeps jobs carrying either tag. That gives you overlap within their union, while excluding jobs carrying neither. The uncomfortable part is that neither calculation needs to contain a programming error. The denominator was decided befo…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dataspryva/counting-remotive-jobs-in-python-keep-the-comparison-group-in-your-cohort-4n1f

## Related notes
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-10-23-your-creator-count-may-be-a-pagination-ceiling-in-disguise]]
- [[2026-09-09-construction-progress-images-metadata-archives-vs-lightweight-python-ocr-reports]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-07-29-python-part-2]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]

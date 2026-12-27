---
title: Track your developer job search with two SQLite tables
date: '2026-12-27'
source: https://dev.to/opplaus/track-your-developer-job-search-with-two-sqlite-tables-54b6
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#career'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-04-reading-medium-articles-by-tag-author-and-publication-with-rss-and-where-it-stops]]'
- '[[2026-08-28-stop-writing-raw-sql-in-your-migrations-most-of-the-time]]'
status: unread
---

> **TL;DR:** Most job search spreadsheets have one row per application and one column called "Status." When a recruiter replies, you change "Applied" to "Interviewing," and the old value is gone. That works until you want to ask a qu…

## What’s new and why it matters
Most job search spreadsheets have one row per application and one column called "Status." When a recruiter replies, you change "Applied" to "Interviewing," and the old value is gone. That works until you want to ask a question. How long did they take to reply? Which resume did I send? Do referrals get me more interviews than job boards? A single status column can't tell you, because each update overwrites the history. The fix is familiar to developers: store events and work out the current state from them. SQLite is enough, and the whole thing fits in one file. The schema One table holds facts…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/opplaus/track-your-developer-job-search-with-two-sqlite-tables-54b6

## Related notes
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-04-reading-medium-articles-by-tag-author-and-publication-with-rss-and-where-it-stops]]
- [[2026-08-28-stop-writing-raw-sql-in-your-migrations-most-of-the-time]]

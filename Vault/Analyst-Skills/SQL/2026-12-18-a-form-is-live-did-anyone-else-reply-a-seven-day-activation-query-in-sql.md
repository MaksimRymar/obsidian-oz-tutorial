---
title: A form is live. Did anyone else reply? A seven-day activation query in SQL
date: '2026-12-18'
source: https://dev.to/art_dvlpr/a-form-is-live-did-anyone-else-reply-a-seven-day-activation-query-in-sql-4jne
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-07-24-you-dont-need-a-backend-to-store-form-submissions-you-need-a-place-to-ask-how-many]]'
- '[[2026-12-05-count-the-support-tickets-your-ai-agent-never-answered]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-08-30-funnel-conversion-in-sql-and-the-step-that-shows-100]]'
- '[[2026-06-08-retention-cohort-analysis-with-plain-sql]]'
- '[[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]'
status: unread
---

> **TL;DR:** I worked on Formiq, a form builder. The event I’d most want to see next to form_published is the first response from someone outside the author's team. Here's the implementation I would test. The examples use fictional d…

## What’s new and why it matters
I worked on Formiq, a form builder. The event I’d most want to see next to form_published is the first response from someone outside the author's team. Here's the implementation I would test. The examples use fictional data. I used AI to help draft this post. Start with three different questions Did the author make a form available? Record form_published after the server commits the publish operation. Did they try to distribute it? Track link_copied separately from invitation_sent . Neither confirms a visit. Did someone respond? Write submission_accepted once for each submission the server acc…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/art_dvlpr/a-form-is-live-did-anyone-else-reply-a-seven-day-activation-query-in-sql-4jne

## Related notes
- [[2026-07-24-you-dont-need-a-backend-to-store-form-submissions-you-need-a-place-to-ask-how-many]]
- [[2026-12-05-count-the-support-tickets-your-ai-agent-never-answered]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-08-30-funnel-conversion-in-sql-and-the-step-that-shows-100]]
- [[2026-06-08-retention-cohort-analysis-with-plain-sql]]
- [[2026-10-15-sql-joins-explained-with-one-tiny-dataset-plus-5-interview-questions]]

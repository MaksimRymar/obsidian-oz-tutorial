---
title: '30 messages an hour: backfilling 606 posts into a second network'
date: '2027-01-02'
source: https://dev.to/mamalubitlal/30-messages-an-hour-backfilling-606-posts-into-a-second-network-o8d
domain: SQL
relevance: 🟡
tags:
- '#career'
- '#sql'
- '#tool'
related:
- '[[2026-11-20-data-science-in-nepal-tried-in-30-minutes-on-real-nepal-data]]'
- '[[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]'
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
- '[[2026-04-03-i-got-tired-of-watching-my-terminal-so-i-built-guga]]'
- '[[2026-12-28-approval-classes-for-service-desk-agents-from-read-only-to-policy-exception]]'
- '[[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]'
status: unread
---

> **TL;DR:** I had 606 posts in one channel and wanted them in a second one. The CLI I used is tied to a personal profile, and that profile may send 30 messages an hour. At the honest rate that is 606 divided by 30, so 21 hours of se…

## What’s new and why it matters
I had 606 posts in one channel and wanted them in a second one. The CLI I used is tied to a personal profile, and that profile may send 30 messages an hour. At the honest rate that is 606 divided by 30, so 21 hours of sending, which is fine. What was not fine was the first version of my script, which treated the limit as an error to retry. What the limit looks like The API does not fail politely. It sends a body like this: { "error" : { "code" : "rate_limited" , "message" : "profile has sent 30 messages in the hour, its limit is 30" , "details" : { "retry_after_ms" : 535430 , "retry_at" : "202…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mamalubitlal/30-messages-an-hour-backfilling-606-posts-into-a-second-network-o8d

## Related notes
- [[2026-11-20-data-science-in-nepal-tried-in-30-minutes-on-real-nepal-data]]
- [[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]
- [[2026-04-03-i-got-tired-of-watching-my-terminal-so-i-built-guga]]
- [[2026-12-28-approval-classes-for-service-desk-agents-from-read-only-to-policy-exception]]
- [[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]

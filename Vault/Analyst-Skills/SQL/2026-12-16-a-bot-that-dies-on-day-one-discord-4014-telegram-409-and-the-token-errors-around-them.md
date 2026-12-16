---
title: 'A bot that dies on day one: Discord 4014, Telegram 409 and the token errors
  around them'
date: '2026-12-16'
source: https://dev.to/mamalubitlal/a-bot-that-dies-on-day-one-discord-4014-telegram-409-and-the-token-errors-around-them-26l1
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-09-16-i-debugged-a-silent-collector-for-48-hours-inotify-still-owned-the-old-inode]]'
- '[[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
status: unread
---

> **TL;DR:** The same three lines show up in almost every "my bot stopped working" post: a Discord bot disconnects with code 4014, a Telegram bot dies with 409 Conflict, or the log fills with 401 Unauthorized. None of these is a cras…

## What’s new and why it matters
The same three lines show up in almost every "my bot stopped working" post: a Discord bot disconnects with code 4014, a Telegram bot dies with 409 Conflict, or the log fills with 401 Unauthorized. None of these is a crash in your code. Each one has a short, specific cause. Discord close code 4014: you asked for an intent you did not enable A Discord bot shuts down right after it connects, with Disconnected with close code 4014 in the log. That code means "disallowed intent". Your code asked for a privileged intent (message content, server members, or presence), and the Developer Portal does no…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mamalubitlal/a-bot-that-dies-on-day-one-discord-4014-telegram-409-and-the-token-errors-around-them-26l1

## Related notes
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-09-16-i-debugged-a-silent-collector-for-48-hours-inotify-still-owned-the-old-inode]]
- [[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]

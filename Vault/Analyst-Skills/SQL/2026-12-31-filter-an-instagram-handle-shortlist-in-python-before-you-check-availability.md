---
title: Filter an Instagram handle shortlist in Python before you check availability
date: '2026-12-31'
source: https://dev.to/gwaanet/filter-an-instagram-handle-shortlist-in-python-before-you-check-availability-48ep
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-12-13-generating-instagram-handle-ideas-from-one-keyword-in-python-four-styles-all-valid]]'
- '[[2026-09-17-i-fact-checked-5-viral-my-ai-bot-made-money-posts-against-primary-data-none-survived]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-10-28-i-built-an-ai-phone-agent-the-voice-was-never-what-made-it-sound-fake]]'
- '[[2026-12-19-the-t-table-i-actually-use-two-tailed-generated-with-scipy]]'
- '[[2026-03-06-beginner-friendly-guide-check-if-binary-string-has-at-most-one-segment-of-ones---problem-1784-c-python-javascript]]'
status: unread
---

> **TL;DR:** You have a list of handle ideas for a new shop account, and half of them are pasted from notes with an @ , a capital letter or a typo. Before you spend time checking which ones are free, it helps to drop the ones that ca…

## What’s new and why it matters
You have a list of handle ideas for a new shop account, and half of them are pasted from notes with an @ , a capital letter or a typo. Before you spend time checking which ones are free, it helps to drop the ones that can never work. The GWAA username generator page lists the rules its ideas follow: lower-case, letters, digits, underscores and dots, at most thirty characters, and never starting or ending with a dot or an underscore. This post turns that list into a short Python filter. GWAA is our own team's tool. The rules as code import re MAX_LEN = 30 ALLOWED = re . compile ( r "[a-z0-9._]+…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gwaanet/filter-an-instagram-handle-shortlist-in-python-before-you-check-availability-48ep

## Related notes
- [[2026-12-13-generating-instagram-handle-ideas-from-one-keyword-in-python-four-styles-all-valid]]
- [[2026-09-17-i-fact-checked-5-viral-my-ai-bot-made-money-posts-against-primary-data-none-survived]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-10-28-i-built-an-ai-phone-agent-the-voice-was-never-what-made-it-sound-fake]]
- [[2026-12-19-the-t-table-i-actually-use-two-tailed-generated-with-scipy]]
- [[2026-03-06-beginner-friendly-guide-check-if-binary-string-has-at-most-one-segment-of-ones---problem-1784-c-python-javascript]]

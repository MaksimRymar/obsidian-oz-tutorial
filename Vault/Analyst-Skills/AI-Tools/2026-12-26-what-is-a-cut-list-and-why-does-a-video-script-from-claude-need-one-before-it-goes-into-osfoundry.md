---
title: What is a cut list, and why does a video script from Claude need one before
  it goes into osFoundry?
date: '2026-12-26'
source: https://dev.to/bbt_c84feb0f535/what-is-a-cut-list-and-why-does-a-video-script-from-claude-need-one-before-it-goes-into-osfoundry-3ika
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]'
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
status: unread
---

> **TL;DR:** A cut list is a table with one row per shot. Each row says which clip it is and how long it stays on screen. A script says what is spoken. A shot list says what to film. The cut list ties the two together in seconds, and…

## What’s new and why it matters
A cut list is a table with one row per shot. Each row says which clip it is and how long it stays on screen. A script says what is spoken. A shot list says what to film. The cut list ties the two together in seconds, and it's the piece that usually goes missing when a video script comes out of a chat with Claude. A row can be this small: 04-elbows | side view, elbows on thighs | 8 s | "Rest your elbows on your thighs..." Four fields, and one of them can be checked with arithmetic: does the sentence fit into eight seconds? A script can have the right length and still not fit Take a 75-second ho…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bbt_c84feb0f535/what-is-a-cut-list-and-why-does-a-video-script-from-claude-need-one-before-it-goes-into-osfoundry-3ika

## Related notes
- [[2026-08-31-how-to-reconcile-two-tables-in-sql-when-the-row-counts-match]]
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]

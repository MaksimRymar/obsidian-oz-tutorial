---
title: Why colors[-1] finds the last Python list item
date: '2026-12-28'
source: https://dev.to/karachitutorsacademy/why-colors-1-finds-the-last-python-list-item-jc3
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-06-20-i-built-a-machine-verifiable-contract-system-for-python-code-heres-how-it-works]]'
- '[[2026-12-16-how-to-find-youtube-outlier-videos-with-python-no-api-key-no-quota]]'
- '[[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-10-26-building-a-reliable-python-client-for-an-async-api]]'
status: unread
---

> **TL;DR:** A class votes on colours for a poster. You want the most recent suggestion even after more students add ideas. Hard-coding index 2 works for exactly three entries. Try it in Python 3 colors = [ "red" , "blue" , "gold" ]…

## What’s new and why it matters
A class votes on colours for a poster. You want the most recent suggestion even after more students add ideas. Hard-coding index 2 works for exactly three entries. Try it in Python 3 colors = [ "red" , "blue" , "gold" ] print ( colors [ - 1 ] ) print ( colors [ len ( colors ) - 1 ] ) Output gold gold For a nonempty list, the final position is one less than its length because counting starts at zero. A negative index counts back from the right. The position just before the last one is -2. Change one thing Append green to the list and predict both lines. Both now show green. For an empty list ei…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/karachitutorsacademy/why-colors-1-finds-the-last-python-list-item-jc3

## Related notes
- [[2026-06-20-i-built-a-machine-verifiable-contract-system-for-python-code-heres-how-it-works]]
- [[2026-12-16-how-to-find-youtube-outlier-videos-with-python-no-api-key-no-quota]]
- [[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-10-26-building-a-reliable-python-client-for-an-async-api]]

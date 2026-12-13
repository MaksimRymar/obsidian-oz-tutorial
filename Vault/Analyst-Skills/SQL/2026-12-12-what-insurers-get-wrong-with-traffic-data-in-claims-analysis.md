---
title: What insurers get wrong with traffic data in claims analysis
date: '2026-12-12'
source: https://dev.to/lovedata83/what-insurers-get-wrong-with-traffic-data-in-claims-analysis-56co
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-12-06-aoc-2026---day-5-rhythmic-factory]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-09-16-sql-joins-with-examples-of-each]]'
- '[[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]'
status: unread
---

> **TL;DR:** Six easy mistakes when you check a claim against hourly road speeds, shown on invented claims placed on real Los Angeles roads, with the SQL and Python I used for each. A claim file says traffic was stopped, or that the…

## What’s new and why it matters
Six easy mistakes when you check a claim against hourly road speeds, shown on invented claims placed on real Los Angeles roads, with the SQL and Python I used for each. A claim file says traffic was stopped, or that the driver was doing the speed limit, and hourly speed data per road looks like an easy way to check it. I tried that on five invented claims placed on real Los Angeles roads and found that the lookup is where it goes wrong: the right number sits next to several wrong ones, on the wrong hour, the wrong date or the other side of the road. Here are the six mistakes I ran into, what t…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/lovedata83/what-insurers-get-wrong-with-traffic-data-in-claims-analysis-56co

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-12-06-aoc-2026---day-5-rhythmic-factory]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-09-16-sql-joins-with-examples-of-each]]
- [[2026-11-29-find-login-streaks-in-sql-with-the-gaps-and-islands-trick-postgresql-and-sqlite]]

---
title: Parsing business opening hours in Python and checking "open now" by time zone
date: '2026-12-07'
source: https://dev.to/ryanmercer/parsing-business-opening-hours-in-python-and-checking-open-now-by-time-zone-390p
domain: SQL
relevance: 🟡
tags:
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-12-04-claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
status: unread
---

> **TL;DR:** Business listings rarely store opening hours as data. They arrive as text: "Mon-Fri 8am-5pm, Sat 9am-12pm, Sun closed", "Tue 7:30am-4:30pm", "24/7". For a listings site such as SeptiCall, which covers septic companies, o…

## What’s new and why it matters
Business listings rarely store opening hours as data. They arrive as text: "Mon-Fri 8am-5pm, Sat 9am-12pm, Sun closed", "Tue 7:30am-4:30pm", "24/7". For a listings site such as SeptiCall, which covers septic companies, one useful thing to show is whether a company is open right now, and the text alone cannot answer that. This post turns those strings into a weekly table with plain Python and checks it against the company's own time zone. Step 1: parse the text into a weekly table import re from datetime import datetime , time from zoneinfo import ZoneInfo DAYS = [ "mon" , "tue" , "wed" , "thu"…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ryanmercer/parsing-business-opening-hours-in-python-and-checking-open-now-by-time-zone-390p

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-12-04-claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]

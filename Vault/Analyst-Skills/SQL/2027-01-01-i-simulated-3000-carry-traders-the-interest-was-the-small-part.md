---
title: I Simulated 3,000 Carry Traders. The Interest Was the Small Part
date: '2027-01-01'
source: https://dev.to/skyrisssecurities/i-simulated-3000-carry-traders-the-interest-was-the-small-part-59a2
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]'
- '[[2026-12-26-what-to-do-after-missing-study-days-six-re-planning-rules-compared-for-a-claude-and-osfoundry-study-plan]]'
- '[[2026-09-24-should-you-pay-rs-50000-to-1-lakh-for-a-sql-course-when-free-is-available]]'
- '[[2026-09-14-agents-for-humans-an-agent-that-refuses-to-guess-what-your-letter-says]]'
- '[[2026-10-02-postgres-internals-in-simple-words-one-example-to-understand-tables-pages-tuples-and-indexes]]'
status: unread
---

> **TL;DR:** A carry trade borrows a currency with low interest and holds one with higher interest. You earn the gap every day. On paper it's a slow, pleasant way to make money. I wanted to see what happens when you add two things th…

## What’s new and why it matters
A carry trade borrows a currency with low interest and holds one with higher interest. You earn the gap every day. On paper it's a slow, pleasant way to make money. I wanted to see what happens when you add two things that people like to ignore: leverage and a bad day. The setup The interest gap is 2.6% a year, close to dollar against yen at the end of 2026. A normal day moves the currency by about 0.45%, up or down, with no direction. In the second version, about once in three years, there's a crash of 3% to 8% in a day. Each test runs for ten years, with 500 traders for every setting. The sc…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/skyrisssecurities/i-simulated-3000-carry-traders-the-interest-was-the-small-part-59a2

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-26-redb-371-props-search-up-to-100x-faster-an-alternative-to-ef-core-or-a-companion-to-it]]
- [[2026-12-26-what-to-do-after-missing-study-days-six-re-planning-rules-compared-for-a-claude-and-osfoundry-study-plan]]
- [[2026-09-24-should-you-pay-rs-50000-to-1-lakh-for-a-sql-course-when-free-is-available]]
- [[2026-09-14-agents-for-humans-an-agent-that-refuses-to-guess-what-your-letter-says]]
- [[2026-10-02-postgres-internals-in-simple-words-one-example-to-understand-tables-pages-tuples-and-indexes]]

---
title: Rate Limiting a Public Quote Endpoint With SQLite and a Token Bucket
date: '2026-12-22'
source: https://dev.to/jadeitesourcing/rate-limiting-a-public-quote-endpoint-with-sqlite-and-a-token-bucket-4lj4
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-09-07-like-in-sql-explained-for-beginners]]'
- '[[2026-08-17-from-30-minutes-to-5-seconds-testing-agent-memory-with-pytest-sqlite]]'
- '[[2026-09-02-deriving-data-quality-rules-from-the-schema-what-the-metadata-already-knows]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
status: unread
---

> **TL;DR:** A public enquiry form is an easy target: a script can submit a hundred quote requests in a minute, filling your inbox with garbage and slowing the site down. You do not need Redis to stop it. For a small catalogue backen…

## What’s new and why it matters
A public enquiry form is an easy target: a script can submit a hundred quote requests in a minute, filling your inbox with garbage and slowing the site down. You do not need Redis to stop it. For a small catalogue backend handling dozens of requests an hour, a token bucket stored in SQLite is enough, survives restarts, and takes about fifty lines of Python. We run something close to this in front of the quote endpoint at https://www.myanmarjadeite.com . Why a token bucket instead of a fixed counter A naive counter resets at the top of each minute, which lets a client send 20 requests at 00:59…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jadeitesourcing/rate-limiting-a-public-quote-endpoint-with-sqlite-and-a-token-bucket-4lj4

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-09-07-like-in-sql-explained-for-beginners]]
- [[2026-08-17-from-30-minutes-to-5-seconds-testing-agent-memory-with-pytest-sqlite]]
- [[2026-09-02-deriving-data-quality-rules-from-the-schema-what-the-metadata-already-knows]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]

---
title: How I Let an LLM Write SQL Without Letting It Touch the Wrong Data - By Gopi
  Gugan
date: '2026-12-28'
source: https://dev.to/gopigugan/how-i-let-an-llm-write-sql-without-letting-it-touch-the-wrong-data-by-gopi-gugan-1deg
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-08-how-i-use-structured-outputs-to-make-llm-responses-reliable-in-production---by-gopi-gugan]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-07-how-i-keep-user-data-safe-when-sending-it-to-an-llm---by-gopi-gugan]]'
- '[[2026-08-16-how-to-turn-plain-english-requirements-into-sql-you-can-actually-trust]]'
- '[[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]'
- '[[2026-07-22-when-to-trust-ai-generated-sql-and-when-not-to]]'
status: unread
---

> **TL;DR:** I'm Gopi Gugan, a software engineer who builds AI features with Python, FastAPI, Postgres/pgvector, and React/TypeScript — you can see more of my work at gopigugan.ca . Text-to-SQL sounds like a perfect LLM feature: let…

## What’s new and why it matters
I'm Gopi Gugan, a software engineer who builds AI features with Python, FastAPI, Postgres/pgvector, and React/TypeScript — you can see more of my work at gopigugan.ca . Text-to-SQL sounds like a perfect LLM feature: let someone ask a question in plain English and get an answer from the database. It is also one of the easiest features to get dangerously wrong, because the model is writing code that runs against real data. Here's how I think about building it safely. The Model Proposes, My Code Disposes The rule I start with is simple: the LLM never gets a database connection. It only returns a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/gopigugan/how-i-let-an-llm-write-sql-without-letting-it-touch-the-wrong-data-by-gopi-gugan-1deg

## Related notes
- [[2026-12-08-how-i-use-structured-outputs-to-make-llm-responses-reliable-in-production---by-gopi-gugan]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-07-how-i-keep-user-data-safe-when-sending-it-to-an-llm---by-gopi-gugan]]
- [[2026-08-16-how-to-turn-plain-english-requirements-into-sql-you-can-actually-trust]]
- [[2026-10-17-server-side-sorting-and-filtering-for-a-react-data-grid-and-five-places-your-sql-quietly-disagree]]
- [[2026-07-22-when-to-trust-ai-generated-sql-and-when-not-to]]

---
title: Why a read-only database user is not enough when connecting AI tools to SQL
date: '2026-12-18'
source: https://dev.to/datahashi/why-a-read-only-database-user-is-not-enough-when-connecting-ai-tools-to-sql-3p1j
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-09-pick-agent-compute-by-blast-radius-not-by-the-price-tag]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-19-how-to-delete-or-update-millions-of-rows-in-sql-server-safely-batching]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]'
- '[[2026-08-20-read-only-by-design-letting-ai-explore-your-database-without-the-risk-of-writes]]'
status: unread
---

> **TL;DR:** Whenever a team hooks up an AI assistant, notebook, or internal analytics tool to PostgreSQL, Snowflake, or BigQuery, the first security step is almost always the same: "We'll give it a read-only database user. It can on…

## What’s new and why it matters
Whenever a team hooks up an AI assistant, notebook, or internal analytics tool to PostgreSQL, Snowflake, or BigQuery, the first security step is almost always the same: "We'll give it a read-only database user. It can only run SELECT , so it can't break anything." A read-only role is necessary, and it stops DROP TABLE , DELETE , and UPDATE . In production, though, SELECT -only credentials still leave four very real blast radii wide open. 1. Runaway cloud warehouse bills from a single SELECT In BigQuery and Snowflake, a completely valid SELECT statement can cost hundreds of dollars in seconds i…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/datahashi/why-a-read-only-database-user-is-not-enough-when-connecting-ai-tools-to-sql-3p1j

## Related notes
- [[2026-09-09-pick-agent-compute-by-blast-radius-not-by-the-price-tag]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-19-how-to-delete-or-update-millions-of-rows-in-sql-server-safely-batching]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-05-03-claudemd-for-postgresql-13-rules-that-make-ai-write-safe-production-ready-sql]]
- [[2026-08-20-read-only-by-design-letting-ai-explore-your-database-without-the-risk-of-writes]]

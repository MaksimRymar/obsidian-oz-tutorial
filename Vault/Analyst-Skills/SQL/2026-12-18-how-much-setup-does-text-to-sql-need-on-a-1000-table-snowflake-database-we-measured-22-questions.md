---
title: How much setup does text-to-SQL need on a 1,000+ table Snowflake database?
  We measured 22 questions
date: '2026-12-18'
source: https://dev.to/ashish_sinha_5241c7673d93/how-much-setup-does-text-to-sql-need-on-a-1000-table-snowflake-database-we-measured-22-questions-3l46
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-06-a-langgraph-sql-agent-that-only-sees-the-tables-it-needs]]'
- '[[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-09-09-six-tables-out-of-260]]'
- '[[2026-10-05-i-gave-my-text-to-sql-agent-a-business-glossary-one-version-helped-a-lot-one-did-nothing]]'
- '[[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]'
status: unread
---

> **TL;DR:** The problem: on a big warehouse, text-to-SQL usually starts with weeks of setup. Someone writes semantic models (tables, joins, metrics, synonyms) before the AI can answer anything. On a database with 1,000+ tables, most…

## What’s new and why it matters
The problem: on a big warehouse, text-to-SQL usually starts with weeks of setup. Someone writes semantic models (tables, joins, metrics, synonyms) before the AI can answer anything. On a database with 1,000+ tables, most of them never get modeled. We wanted to know what that setup actually buys, so we measured it. The test One Snowflake database, 1,000+ tables across 12 schemas 22 questions: single-table, multi-table, tricky business rules, and a 3-turn follow-up chat Same model family for both, every answer checked by hand The two setups Cortex Agent with 24 semantic views. We generated them…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ashish_sinha_5241c7673d93/how-much-setup-does-text-to-sql-need-on-a-1000-table-snowflake-database-we-measured-22-questions-3l46

## Related notes
- [[2026-11-06-a-langgraph-sql-agent-that-only-sees-the-tables-it-needs]]
- [[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-09-09-six-tables-out-of-260]]
- [[2026-10-05-i-gave-my-text-to-sql-agent-a-business-glossary-one-version-helped-a-lot-one-did-nothing]]
- [[2026-12-07-i-put-claude-opus-55-and-gpt-62-astra-on-call-for-my-oracle-database]]

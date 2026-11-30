---
title: 'Codd''s relational model, 1970: one fact in one place, for your agent too'
date: '2026-11-30'
source: https://dev.to/jacob_baruch_2a2aec3f6e3c/codds-relational-model-1970-one-fact-in-one-place-for-your-agent-too-4beg
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]'
- '[[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]'
status: unread
---

> **TL;DR:** TL;DR. In 1970 Edgar F. Codd proposed keeping data as plain tables and sparing users from knowing how it is stored. The same paper discussed redundancy and consistency: stored data that can be derived from other stored d…

## What’s new and why it matters
TL;DR. In 1970 Edgar F. Codd proposed keeping data as plain tables and sparing users from knowing how it is stored. The same paper discussed redundancy and consistency: stored data that can be derived from other stored data, and stored values that must agree with the rules tying them together. Copies that drift apart are the everyday form of that problem, and the step from the paper to your tools is my reading. Your startup probably keeps a customer's plan in the users table, in billing and in the CRM. An AI agent that reads one copy can answer from it, and nothing in the answer says the copie…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jacob_baruch_2a2aec3f6e3c/codds-relational-model-1970-one-fact-in-one-place-for-your-agent-too-4beg

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-20-sql-joins-finally-made-sense-when-i-stopped-memorizing-them]]
- [[2026-09-09-sql-joins-in-postgresql-patients-doctors-and-the-rows-that-go-missing]]

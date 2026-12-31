---
title: Which JOIN Should Your AI Agent Use? Build Two Semantic Layers in SQL and Python
date: '2026-12-31'
source: https://dev.to/arisyn/which-join-should-your-ai-agent-use-build-two-semantic-layers-in-sql-and-python-8m3
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tableau'
- '#tool'
related:
- '[[2026-12-29-when-the-dashboard-sql-and-business-metric-disagree]]'
- '[[2026-12-29-replaying-sqlite-price-snapshots-do-nothing-or-do-update]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-02-how-to-test-ai-generated-sql-before-using-it-in-production]]'
- '[[2026-12-25-a-beginners-guide-to-sql-joins]]'
- '[[2026-08-28-an-erd-mcp-server-ai-agents-that-follow-your-naming-standard]]'
status: unread
---

> **TL;DR:** A production planner asks an AI assistant how many units of part P-17 are at the East plant. The assistant says 800 . The warehouse team counts 500 . I ran both queries against the same three rows. Every key matched. Bot…

## What’s new and why it matters
A production planner asks an AI assistant how many units of part P-17 are at the East plant. The assistant says 800 . The warehouse team counts 500 . I ran both queries against the same three rows. Every key matched. Both queries preserved the company total of 1,200 units. A foreign key check would happily pass either one. The difference came down to which column the query used to interpret East . I got the idea for this experiment from PGi’s manufacturing seminar with Denodo and Tableau . PGi described an enterprise semantic layer for governed data access and a business semantic layer for sha…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/arisyn/which-join-should-your-ai-agent-use-build-two-semantic-layers-in-sql-and-python-8m3

## Related notes
- [[2026-12-29-when-the-dashboard-sql-and-business-metric-disagree]]
- [[2026-12-29-replaying-sqlite-price-snapshots-do-nothing-or-do-update]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-02-how-to-test-ai-generated-sql-before-using-it-in-production]]
- [[2026-12-25-a-beginners-guide-to-sql-joins]]
- [[2026-08-28-an-erd-mcp-server-ai-agents-that-follow-your-naming-standard]]

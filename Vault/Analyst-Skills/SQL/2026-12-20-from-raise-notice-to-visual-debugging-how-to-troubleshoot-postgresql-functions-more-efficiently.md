---
title: 'From RAISE NOTICE to Visual Debugging: How to Troubleshoot PostgreSQL Functions
  More Efficiently'
date: '2026-12-20'
source: https://dev.to/samantha_brauer/from-raise-notice-to-visual-debugging-how-to-troubleshoot-postgresql-functions-more-efficiently-1n7h
domain: SQL
relevance: 🟡
tags:
- '#feature'
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]'
- '[[2026-12-15-ai-written-sql-fast-sure-but-would-you-trust-that-lump]]'
- '[[2026-10-09-how-to-test-tool-calling-in-your-ai-agent-one-decision-at-a-time]]'
- '[[2026-05-02-ai-sql-assistant-or-mcp-database-server-they-are-not-the-same-thing]]'
- '[[2026-07-24-ai-generated-sql-has-a-silent-failure-problem-heres-a-way-to-catch-it]]'
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
status: unread
---

> **TL;DR:** Your function runs without errors. It just returns the wrong number. So you add RAISE NOTICE, run it, read the output, add another RAISE NOTICE, and run it again. Twenty minutes later, you know a lot about your print sta…

## What’s new and why it matters
Your function runs without errors. It just returns the wrong number. So you add RAISE NOTICE, run it, read the output, add another RAISE NOTICE, and run it again. Twenty minutes later, you know a lot about your print statements and still not much about the bug. Let's take a small example and see how the same problem looks in a visual debugger. A Function That Looks Fine This function applies a customer discount and caps it at 30%: CREATE OR REPLACE FUNCTION final_price ( p_price numeric , p_discount numeric ) RETURNS numeric LANGUAGE plpgsql AS $$ DECLARE v_rate numeric ; v_total numeric ; BEG…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/samantha_brauer/from-raise-notice-to-visual-debugging-how-to-troubleshoot-postgresql-functions-more-efficiently-1n7h

## Related notes
- [[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]
- [[2026-12-15-ai-written-sql-fast-sure-but-would-you-trust-that-lump]]
- [[2026-10-09-how-to-test-tool-calling-in-your-ai-agent-one-decision-at-a-time]]
- [[2026-05-02-ai-sql-assistant-or-mcp-database-server-they-are-not-the-same-thing]]
- [[2026-07-24-ai-generated-sql-has-a-silent-failure-problem-heres-a-way-to-catch-it]]
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]

---
title: Is a read-only database connection enough for Claude Code, and what osFoundry
  access grants add
date: '2026-12-28'
source: https://dev.to/bbt_c84feb0f535/is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add-17cc
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]'
- '[[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]'
- '[[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]'
- '[[2026-08-21-which-sql-database-should-you-install]]'
- '[[2026-09-07-your-text-to-sql-agent-picks-tables-before-security-runs-heres-the-fix]]'
status: unread
---

> **TL;DR:** The Claude Code documentation gives one sentence of advice on databases: use a read-only database user in the connection string so the queries Claude runs cannot modify data ( MCP docs , read 25 December 2026). The sente…

## What’s new and why it matters
The Claude Code documentation gives one sentence of advice on databases: use a read-only database user in the connection string so the queries Claude runs cannot modify data ( MCP docs , read 25 December 2026). The sentence is correct. It also leaves open the questions people ask right after reading it, in comment threads and in the security write-ups of the last eighteen months. This note takes those questions one at a time, answers each with a small test on a throwaway SQLite file about a tea shop, and uses the access grant list in osFoundry as a picture of what the permission should look li…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/bbt_c84feb0f535/is-a-read-only-database-connection-enough-for-claude-code-and-what-osfoundry-access-grants-add-17cc

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-12-25-select-for-update-what-the-waiting-transaction-sees-after-commit-or-rollback]]
- [[2026-09-28-set-based-vs-row-by-row-postgresql-refresh-from-114-to-12-seconds]]
- [[2026-12-21-keyset-pagination-that-does-not-skip-rows-when-timestamps-tie]]
- [[2026-08-21-which-sql-database-should-you-install]]
- [[2026-09-07-your-text-to-sql-agent-picks-tables-before-security-runs-heres-the-fix]]

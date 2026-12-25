---
title: Parsing Snowflake EXPLAIN JSON and Blocking Runaway Queries via Public DataGrip
  SDK APIs
date: '2026-12-25'
source: https://dev.to/bearcatty/parsing-snowflake-explain-json-and-blocking-runaway-queries-via-public-datagrip-sdk-apis-508f
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#library'
- '#sql'
related:
- '[[2026-06-12-why-your-ai-agent-logs-are-not-evidence-and-what-to-do-about-it]]'
- '[[2026-12-18-why-a-read-only-database-user-is-not-enough-when-connecting-ai-tools-to-sql]]'
- '[[2026-05-31-i-didnt-have-a-pc-for-my-database-class-so-i-built-my-own-t-sql-sandbox-in-the-browser]]'
- '[[2026-07-20-building-a-right-click-query-this-file-workflow-in-vs-code-with-duckdb]]'
- '[[2026-03-21-snowflake-vs-redshift-vs-bigquery-which-one-should-you-use]]'
- '[[2026-08-11-why-naive-sql-formatters-break-queries-and-how-parser-based-formatting-works]]'
status: unread
---

> **TL;DR:** When building a plugin for DataGrip or IntelliJ IDEA Ultimate, it is tempting to hook directly into internal database classes like DbDataSource or DatabaseConnectionInterceptor . Those classes look convenient in a decomp…

## What’s new and why it matters
When building a plugin for DataGrip or IntelliJ IDEA Ultimate, it is tempting to hook directly into internal database classes like DbDataSource or DatabaseConnectionInterceptor . Those classes look convenient in a decompiler, but they are marked @ApiStatus.Internal and routinely break across minor IDE updates or fail JetBrains Plugin Verifier. Here is how we built a pre-execution SQL cost and warehouse guard using strictly public APIs in DataGrip 2026.3.2 ( sinceBuild = 253 ) with zero @ApiStatus.Internal usages. 1. Auditing Public vs Internal Bytecode First Before writing plugin code, we ran…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bearcatty/parsing-snowflake-explain-json-and-blocking-runaway-queries-via-public-datagrip-sdk-apis-508f

## Related notes
- [[2026-06-12-why-your-ai-agent-logs-are-not-evidence-and-what-to-do-about-it]]
- [[2026-12-18-why-a-read-only-database-user-is-not-enough-when-connecting-ai-tools-to-sql]]
- [[2026-05-31-i-didnt-have-a-pc-for-my-database-class-so-i-built-my-own-t-sql-sandbox-in-the-browser]]
- [[2026-07-20-building-a-right-click-query-this-file-workflow-in-vs-code-with-duckdb]]
- [[2026-03-21-snowflake-vs-redshift-vs-bigquery-which-one-should-you-use]]
- [[2026-08-11-why-naive-sql-formatters-break-queries-and-how-parser-based-formatting-works]]

---
title: 'Spring Boot Testcontainers: integration tests on PostgreSQL'
date: '2026-12-23'
source: https://dev.to/duong_vu_849ad2e23c665cff/spring-boot-testcontainers-integration-tests-on-postgresql-5518
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]'
- '[[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-28-gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data]]'
- '[[2026-10-12-introducing-sqlsift-schema-aware-static-analysis-for-sql-no-database-needed]]'
- '[[2026-10-27-sqlcmd-scripting-variable-not-defined-why-breaks-your-script-and-how-to-fix-it]]'
status: unread
---

> **TL;DR:** Originally published at Shipped Code . Your repository tests pass on H2, and then the first migration fails on the real PostgreSQL. Testcontainers, a Java library that starts throwaway Docker containers from your tests,…

## What’s new and why it matters
Originally published at Shipped Code . Your repository tests pass on H2, and then the first migration fails on the real PostgreSQL. Testcontainers, a Java library that starts throwaway Docker containers from your tests, closes that gap: your tests run on the same PostgreSQL as production. Add spring-boot-testcontainers and the Testcontainers PostgreSQL module, declare a PostgreSQLContainer bean with @ServiceConnection in a test configuration, and @Import it. Spring Boot starts the container and points the datasource at it, so you no longer need @DynamicPropertySource . package dev . duongvu .…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/duong_vu_849ad2e23c665cff/spring-boot-testcontainers-integration-tests-on-postgresql-5518

## Related notes
- [[2026-11-11-your-unique-constraint-in-postgresql-lets-duplicates-through-here-is-how-to-find-every-one]]
- [[2026-11-12-a-createdat-only-cursor-lost-587-rows-even-with-clocktimestamp-and-microseconds]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-28-gin-or-gist-how-i-pick-a-postgres-index-for-non-scalar-data]]
- [[2026-10-12-introducing-sqlsift-schema-aware-static-analysis-for-sql-no-database-needed]]
- [[2026-10-27-sqlcmd-scripting-variable-not-defined-why-breaks-your-script-and-how-to-fix-it]]

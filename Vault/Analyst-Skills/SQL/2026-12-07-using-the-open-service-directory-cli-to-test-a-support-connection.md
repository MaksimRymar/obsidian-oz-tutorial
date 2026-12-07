---
title: Using the Open Service Directory CLI to test a support connection
date: '2026-12-07'
source: https://zendesk.engineering/using-the-open-service-directory-cli-to-test-a-support-connection-aece74830a09?source=rss----a88376ea904a---4
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-12-building-an-open-service-directory-registry-for-your-platforms-support-services]]'
- '[[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]'
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
- '[[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]'
- '[[2026-12-04-best-ai-agents-for-beginners-start-free-with-smolagents-step-by-step]]'
- '[[2026-06-18-building-an-mcp-sql-tool-that-lets-llms-query-live-databases-with-wanaku]]'
status: unread
---

> **TL;DR:** Part 3 of 3: For platform engineers checking a support integration and developers adding OSD to an AI assistant. If you operate a registry or expose a brand’s support service, you need to see what an AI assistant receive…

## What’s new and why it matters
Part 3 of 3: For platform engineers checking a support integration and developers adding OSD to an AI assistant. If you operate a registry or expose a brand’s support service, you need to see what an AI assistant receives: can it find the intended entry, check the brand’s endorsement, and reach the service? If you’re building the AI assistant, those are the steps your client code needs to handle. The Open Service Directory (OSD) command-line interface, or CLI, lets you exercise that integration before writing a client around it. You can send the search request with curl, but checking the retur…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://zendesk.engineering/using-the-open-service-directory-cli-to-test-a-support-connection-aece74830a09?source=rss----a88376ea904a---4

## Related notes
- [[2026-11-12-building-an-open-service-directory-registry-for-your-platforms-support-services]]
- [[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]
- [[2026-11-11-setting-up-postgresql-with-docker-psql-and-pgadmin]]
- [[2026-12-04-best-ai-agents-for-beginners-start-free-with-smolagents-step-by-step]]
- [[2026-06-18-building-an-mcp-sql-tool-that-lets-llms-query-live-databases-with-wanaku]]

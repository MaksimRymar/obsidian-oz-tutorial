---
title: Querying a Kafka Streams state store with SQL
date: '2026-11-28'
source: https://dev.to/alginte/querying-a-kafka-streams-state-store-with-sql-1ek0
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-26-querying-a-kafka-topic-with-sql-from-the-console]]'
- '[[2026-09-15-sql-joins-explained]]'
- '[[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]'
status: unread
---

> **TL;DR:** A question about a Kafka system rarely stays in one place. The records are in topics. What the Streams apps have computed is in their state stores. Data from outside the cluster, owned by other systems, arrives as files…

## What’s new and why it matters
A question about a Kafka system rarely stays in one place. The records are in topics. What the Streams apps have computed is in their state stores. Data from outside the cluster, owned by other systems, arrives as files exported from them. Each is usually read with its own tool: a topic browser, a store inspector, a spreadsheet. In SQL, a question that spans two or more of them is one join, which brings tables from different sources into one answer. That is why we brought SQL into the console, with DuckDB as its engine. Our previous post showed kafka_topic() , which reads a topic, joined with…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/alginte/querying-a-kafka-streams-state-store-with-sql-1ek0

## Related notes
- [[2026-11-26-querying-a-kafka-topic-with-sql-from-the-console]]
- [[2026-09-15-sql-joins-explained]]
- [[2026-10-16-an-ai-explained-sql-group-by-in-four-lines-one-of-them-is-wrong]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-10-26-sql-joins-explained-inner-left-right-and-full-with-examples]]

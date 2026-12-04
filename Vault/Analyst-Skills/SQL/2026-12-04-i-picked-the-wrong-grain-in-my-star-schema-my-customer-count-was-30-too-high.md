---
title: I picked the wrong grain in my star schema. My customer count was 30% too high.
date: '2026-12-04'
source: https://dev.to/abiralpokhrellearns/i-picked-the-wrong-grain-in-my-star-schema-my-customer-count-was-30-too-high-bk8
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-09-08-cassandra-scylladb-wide-column-data-modeling-done-right]]'
- '[[2026-08-27-i-gave-an-llm-the-keys-to-a-multi-tenant-database]]'
- '[[2026-05-31-i-built-a-release-intelligence-agent-in-4-days-with-coral-groq-and-claude-code-heres-the-exact-route]]'
- '[[2026-09-23-fact-table-patterns-transaction-periodic-snapshot-accumulating-snapshot-facts]]'
- '[[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
status: unread
---

> **TL;DR:** I built an end-to-end ecommerce pipeline on the Brazilian Olist dataset, about 100,000 orders. Star schema in Postgres, dbt doing the modeling, Airflow running it daily, Kafka and Spark for a simulated live order stream.…

## What’s new and why it matters
I built an end-to-end ecommerce pipeline on the Brazilian Olist dataset, about 100,000 orders. Star schema in Postgres, dbt doing the modeling, Airflow running it daily, Kafka and Spark for a simulated live order stream. The repo is ecommerce-data-platform on my GitHub. Two fact tables: fct_orders at order grain, fct_order_items at line-item grain. That split was the one decision that shaped everything downstream. Every question about basket size, revenue per order, or items per order depends on which fact you ask. Get the grain wrong and the query looks fine while the answer is wrong. The mis…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/abiralpokhrellearns/i-picked-the-wrong-grain-in-my-star-schema-my-customer-count-was-30-too-high-bk8

## Related notes
- [[2026-09-08-cassandra-scylladb-wide-column-data-modeling-done-right]]
- [[2026-08-27-i-gave-an-llm-the-keys-to-a-multi-tenant-database]]
- [[2026-05-31-i-built-a-release-intelligence-agent-in-4-days-with-coral-groq-and-claude-code-heres-the-exact-route]]
- [[2026-09-23-fact-table-patterns-transaction-periodic-snapshot-accumulating-snapshot-facts]]
- [[2026-08-11-sql-joins-how-to-join-two-tables-without-losing-or-doubling-rows]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]

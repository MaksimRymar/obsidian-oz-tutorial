---
title: 'Fraud Detection in Pure SQL: Building a Classifier with BigQuery ML'
date: '2026-12-07'
source: https://dev.to/mamakarjetti/fraud-detection-in-pure-sql-building-a-classifier-with-bigquery-ml-4blf
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-04-10-sql-case-expressions-write-smarter-queries-with-conditional-logic]]'
- '[[2026-12-06-aoc-2026---day-5-rhythmic-factory]]'
- '[[2026-09-14-keeping-strands-agents-honest-in-a-household-money-app]]'
- '[[2026-10-14-the-5-mistakes-i-made-as-a-beginner-data-analyst-and-how-to-fix-them]]'
- '[[2026-08-21-mariadb-106-to-130-for-wordpress-only-one-upgrade-actually-does-anything-benchmark]]'
status: unread
---

> **TL;DR:** How to train, evaluate and deploy a fraud classifier without moving data out of your warehouse. Most fraud detection projects start with the same step: export the data, move it into a notebook, and train a model somewher…

## What’s new and why it matters
How to train, evaluate and deploy a fraud classifier without moving data out of your warehouse. Most fraud detection projects start with the same step: export the data, move it into a notebook, and train a model somewhere else. But if your transaction data already lives in BigQuery, there's a simpler question worth asking: What if the model could come to the data, instead of the data going to the model? BigQuery ML lets you build machine learning models with SQL, directly where the data is stored. No export jobs, no separate training cluster, and no second copy of sensitive financial data to s…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/mamakarjetti/fraud-detection-in-pure-sql-building-a-classifier-with-bigquery-ml-4blf

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-04-10-sql-case-expressions-write-smarter-queries-with-conditional-logic]]
- [[2026-12-06-aoc-2026---day-5-rhythmic-factory]]
- [[2026-09-14-keeping-strands-agents-honest-in-a-household-money-app]]
- [[2026-10-14-the-5-mistakes-i-made-as-a-beginner-data-analyst-and-how-to-fix-them]]
- [[2026-08-21-mariadb-106-to-130-for-wordpress-only-one-upgrade-actually-does-anything-benchmark]]

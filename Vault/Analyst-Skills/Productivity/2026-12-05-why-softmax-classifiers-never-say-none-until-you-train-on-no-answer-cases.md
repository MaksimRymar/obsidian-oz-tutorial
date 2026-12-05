---
title: Why Softmax Classifiers Never Say "None" Until You Train on No-Answer Cases
date: '2026-12-05'
source: https://towardsdatascience.com/why-softmax-classifiers-never-say-none-until-you-train-on-no-answer-cases/
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#tool'
related:
- '[[2026-11-02-7-sql-checks-i-run-before-uat-sign-off-with-queries-you-can-copy]]'
- '[[2026-09-27-graphrag-with-typesafe-jev-a-system-one-approach-to-scalable-knowledge-graphs]]'
- '[[2026-05-20-optimizing-ai-agent-planning-with-operations-research-and-data-science]]'
- '[[2026-08-27-i-trained-six-models-for-fraud-detection-and-the-best-one-isnt-in-production]]'
- '[[2026-03-02-how-to-hash-passwords-in-python-and-encrypt-sensitive-data-the-right-way]]'
- '[[2026-09-22-duckdb-on-the-apple-silicon-gpu-plain-sql-19-of-22-tpc-h-queries-on-the-macs-own-gpu-and-a-rule-that-says-never-slower]]'
status: unread
---

> **TL;DR:** An ablation on 7,537 cases shows a plain softmax with a threshold falls to 61% right decisions, while models trained on no-answer cases reach about 69%. The post Why Softmax Classifiers Never Say "None" Until You Train o…

## What’s new and why it matters
An ablation on 7,537 cases shows a plain softmax with a threshold falls to 61% right decisions, while models trained on no-answer cases reach about 69%. The post Why Softmax Classifiers Never Say "None" Until You Train on No-Answer Cases appeared first on Towards Data Science .

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://towardsdatascience.com/why-softmax-classifiers-never-say-none-until-you-train-on-no-answer-cases/

## Related notes
- [[2026-11-02-7-sql-checks-i-run-before-uat-sign-off-with-queries-you-can-copy]]
- [[2026-09-27-graphrag-with-typesafe-jev-a-system-one-approach-to-scalable-knowledge-graphs]]
- [[2026-05-20-optimizing-ai-agent-planning-with-operations-research-and-data-science]]
- [[2026-08-27-i-trained-six-models-for-fraud-detection-and-the-best-one-isnt-in-production]]
- [[2026-03-02-how-to-hash-passwords-in-python-and-encrypt-sensitive-data-the-right-way]]
- [[2026-09-22-duckdb-on-the-apple-silicon-gpu-plain-sql-19-of-22-tpc-h-queries-on-the-macs-own-gpu-and-a-rule-that-says-never-slower]]

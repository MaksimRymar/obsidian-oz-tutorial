---
title: mypy Cannot Find Implementation or Library Stub for Module
date: '2026-12-05'
source: https://dev.to/andrewll/mypy-cannot-find-implementation-or-library-stub-for-module-4m96
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-04-28-fix-python-imports-in-jupyter-notebooks]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
- '[[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
status: unread
---

> **TL;DR:** Your editor shows no squiggles, but the CI job fails with: services/api/src/api/routes.py:3: error: Cannot find implementation or library stub for module named "shared.models" Found 1 error in 1 file (checked 12 source f…

## What’s new and why it matters
Your editor shows no squiggles, but the CI job fails with: services/api/src/api/routes.py:3: error: Cannot find implementation or library stub for module named "shared.models" Found 1 error in 1 file (checked 12 source files) Pylance resolves shared.models without complaint, so the code looks fine. The mismatch is not a bug in either tool. mypy and Pylance read different configuration files, build different module search paths, and may inspect different interpreters. This article shows why the error appears, how to configure both checkers for a src layout and local packages, and how to run the…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/andrewll/mypy-cannot-find-implementation-or-library-stub-for-module-4m96

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-04-28-fix-python-imports-in-jupyter-notebooks]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
- [[2026-08-11-sql-aliases-how-to-read-a-query-out-loud]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]

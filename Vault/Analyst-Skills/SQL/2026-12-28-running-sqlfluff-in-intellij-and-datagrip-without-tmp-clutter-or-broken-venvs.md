---
title: Running SQLFluff in IntelliJ and DataGrip without .tmp clutter or broken venvs
date: '2026-12-28'
source: https://dev.to/geeteshgupta/running-sqlfluff-in-intellij-and-datagrip-without-tmp-clutter-or-broken-venvs-3f12
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-04-04-i-tried-to-analyze-sql-lineage-across-15-databases-everything-broke-until-i-did-this]]'
- '[[2026-09-08-subqueries-vs-ctes-the-sql-showdown-you-didnt-know-you-needed]]'
- '[[2026-11-29-a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest]]'
- '[[2026-07-21-specjudge-which-ai-model-is-right-sized-for-your-project-ask-your-specs]]'
- '[[2026-11-29-replace-pip-venv-and-pyenv-with-uv-one-tool-for-installs-environments-and-python-versions]]'
- '[[2026-06-16-sql-or-python-the-line-is-sharper-than-you-think-with-code]]'
status: unread
---

> **TL;DR:** If you work in a dbt or analytics repo with sqlfluff enforced in CI, you know the rhythm: write a 120-line Snowflake or BigQuery model in DataGrip, open a PR, and watch CI reject it because LT01 flagged a trailing space…

## What’s new and why it matters
If you work in a dbt or analytics repo with sqlfluff enforced in CI, you know the rhythm: write a 120-line Snowflake or BigQuery model in DataGrip, open a PR, and watch CI reject it because LT01 flagged a trailing space and CP01 hated a lowercase select . When I tried wiring SQLFluff into IntelliJ and DataGrip through external tools and older wrapper plugins, two annoyances kept breaking my workflow: random *.sql.tmp scratch files showing up in git status , and constant "sqlfluff: command not found" popups whenever I switched between uv , poetry , and venv projects. Here is the core trick that…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/geeteshgupta/running-sqlfluff-in-intellij-and-datagrip-without-tmp-clutter-or-broken-venvs-3f12

## Related notes
- [[2026-04-04-i-tried-to-analyze-sql-lineage-across-15-databases-everything-broke-until-i-did-this]]
- [[2026-09-08-subqueries-vs-ctes-the-sql-showdown-you-didnt-know-you-needed]]
- [[2026-11-29-a-unit-of-work-for-sqlalchemy-21-one-commit-per-use-case-a-fake-for-pytest]]
- [[2026-07-21-specjudge-which-ai-model-is-right-sized-for-your-project-ask-your-specs]]
- [[2026-11-29-replace-pip-venv-and-pyenv-with-uv-one-tool-for-installs-environments-and-python-versions]]
- [[2026-06-16-sql-or-python-the-line-is-sharper-than-you-think-with-code]]

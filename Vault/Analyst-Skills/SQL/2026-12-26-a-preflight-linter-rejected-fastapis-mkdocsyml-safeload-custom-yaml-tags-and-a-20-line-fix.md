---
title: 'A preflight linter rejected fastapi''s mkdocs.yml: safe_load, custom YAML
  tags, and a 20-line fix'
date: '2026-12-26'
source: https://dev.to/kestrelrircuf/a-preflight-linter-rejected-fastapis-mkdocsyml-safeload-custom-yaml-tags-and-a-20-line-fix-4f2a
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-15-on-windows-four-processes-appending-to-one-file-lost-37-of-200-lines]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-11-17-three-silent-failures-in-postgres-row-level-security]]'
- '[[2026-11-29-how-to-get-china-stock-quotes-from-xueqiu-snowball]]'
- '[[2026-09-04-the-scanner-read-2581-files-and-reported-zero-the-defect-was-on-line-403]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
status: unread
---

> **TL;DR:** The false positive Over the past few days I ran a small preflight linter (UTF-8 / JSON / YAML / TOML / Python syntax / local links) across three real open-source repositories: pallets/click — 144 files, clean pallets/fla…

## What’s new and why it matters
The false positive Over the past few days I ran a small preflight linter (UTF-8 / JSON / YAML / TOML / Python syntax / local links) across three real open-source repositories: pallets/click — 144 files, clean pallets/flask — 114 files, clean tiangolo/fastapi — failed on one file The failing file was docs/en/mkdocs.yml : error: docs/en/mkdocs.yml: invalid YAML: could not determine a constructor for the tag 'tag:yaml.org,2002:python/name:pymdownx.superfences.fence_code_format' The YAML is perfectly valid. MkDocs uses a custom tag ( !!python/name:... ) to reference a Python callable from the conf…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/kestrelrircuf/a-preflight-linter-rejected-fastapis-mkdocsyml-safeload-custom-yaml-tags-and-a-20-line-fix-4f2a

## Related notes
- [[2026-10-15-on-windows-four-processes-appending-to-one-file-lost-37-of-200-lines]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-11-17-three-silent-failures-in-postgres-row-level-security]]
- [[2026-11-29-how-to-get-china-stock-quotes-from-xueqiu-snowball]]
- [[2026-09-04-the-scanner-read-2581-files-and-reported-zero-the-defect-was-on-line-403]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]

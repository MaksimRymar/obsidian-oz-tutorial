---
title: My update command rewrote three fields when the flag was omitted
date: '2026-12-16'
source: https://dev.to/jonasfilhodev/my-update-command-rewrote-three-fields-when-the-flag-was-omitted-1laf
domain: SQL
relevance: 🟡
tags:
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-11-08-48-hour-field-notes-same-prompt-two-json-shapes-and-a-validator-that-passed-both]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-12-08-what-number-is-this-if-the-voicemail-was-silent-or-the-line-held-only-background-noise-logging-audible-residue-in-python]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
status: unread
---

> **TL;DR:** My update command rewrote three fields when the flag was omitted I publish everything I build to a small private ops portal: scheduled job reports, generated images, deploys, drafts of articles. Each item is a JSON file…

## What’s new and why it matters
My update command rewrote three fields when the flag was omitted I publish everything I build to a small private ops portal: scheduled job reports, generated images, deploys, drafts of articles. Each item is a JSON file under data/publications/ , and one Python CLI called publicar writes those files. A subcommand creates a record, the same subcommand with --atualizar <id> edits one that already exists, a validar subcommand checks the manifest, and a deploy script pushes the directory to the nginx webroot. Creating and updating go through the same function, cmd_publicar , and that is where the…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jonasfilhodev/my-update-command-rewrote-three-fields-when-the-flag-was-omitted-1laf

## Related notes
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-11-08-48-hour-field-notes-same-prompt-two-json-shapes-and-a-validator-that-passed-both]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-12-08-what-number-is-this-if-the-voicemail-was-silent-or-the-line-held-only-background-noise-logging-audible-residue-in-python]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]

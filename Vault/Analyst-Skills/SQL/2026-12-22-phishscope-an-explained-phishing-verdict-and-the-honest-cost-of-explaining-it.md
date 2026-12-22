---
title: 'PhishScope: an explained phishing verdict, and the honest cost of explaining
  it'
date: '2026-12-22'
source: https://dev.to/dwivedula_samrudh_e8cad8d/phishscope-an-explained-phishing-verdict-and-the-honest-cost-of-explaining-it-23n7
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-10-23-twelve-selects-for-the-list-and-six-filtered-counts-for-the-page-and-the-only-shared-code-is-three-sql-fragments]]'
- '[[2026-09-22-our-product-search-only-returns-rows-the-scanner-can-actually-answer-for]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-11-12-i-taught-a-dead-repo-to-talk-it-only-answers-from-its-own-commit-history]]'
status: unread
---

> **TL;DR:** A phishing triage tool has one job that a classifier does not: tell the analyst why . "This message is malicious, 94% confident" is not actionable. "DMARC failed, the display name is spoofing a bank, and the only link is…

## What’s new and why it matters
A phishing triage tool has one job that a classifier does not: tell the analyst why . "This message is malicious, 94% confident" is not actionable. "DMARC failed, the display name is spoofing a bank, and the only link is a punycode lookalike of its domain" is actionable, and it is something a person can disagree with on the evidence. PhishScope reads a raw .eml and returns an explained verdict: what the receiving mail server said about SPF, DKIM and DMARC, every link and attachment that carries risk, a 0-100 score built from named evidence, and the action to take. It runs as a CLI, as JSON, as…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dwivedula_samrudh_e8cad8d/phishscope-an-explained-phishing-verdict-and-the-honest-cost-of-explaining-it-23n7

## Related notes
- [[2026-03-30-database-indexing-explained-whats-actually-happening-under-the-hood]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-10-23-twelve-selects-for-the-list-and-six-filtered-counts-for-the-page-and-the-only-shared-code-is-three-sql-fragments]]
- [[2026-09-22-our-product-search-only-returns-rows-the-scanner-can-actually-answer-for]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-11-12-i-taught-a-dead-repo-to-talk-it-only-answers-from-its-own-commit-history]]

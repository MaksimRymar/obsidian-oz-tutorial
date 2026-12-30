---
title: Browser Agent Domain Allowlist Not Working? Blame the Wildcard
date: '2026-12-30'
source: https://dev.to/leandrocaladoapiglitch/browser-agent-domain-allowlist-not-working-blame-the-wildcard-48e2
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
- '[[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]'
- '[[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
status: unread
---

> **TL;DR:** Harness engineering for AI agents · December 29, 2026 · by Leandro Calado A browser agent domain allowlist that looks right can still open the wrong site. In browser-use 1.0.12, a rule ending in a wildcard accepted an un…

## What’s new and why it matters
Harness engineering for AI agents · December 29, 2026 · by Leandro Calado A browser agent domain allowlist that looks right can still open the wrong site. In browser-use 1.0.12, a rule ending in a wildcard accepted an unrelated host. I ran 18 addresses through nine matchers: in that library, plain rules let nothing wrong through and trailing wildcards let through 2 or 3 of 12. By Leandro Calado. The flaw is public as CVE-2026-160849 , published on December 28, 2026 and rated medium (5.3 in CVSS 4.0). It affects browser-use, a Python library that lets an AI agent drive a browser, up to version…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/leandrocaladoapiglitch/browser-agent-domain-allowlist-not-working-blame-the-wildcard-48e2

## Related notes
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
- [[2026-12-28-i-told-my-coding-agent-the-same-thing-twice-so-i-built-a-harness-that-remembers]]
- [[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]

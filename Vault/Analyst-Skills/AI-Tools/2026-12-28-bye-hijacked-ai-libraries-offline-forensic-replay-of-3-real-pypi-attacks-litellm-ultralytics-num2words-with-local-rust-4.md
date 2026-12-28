---
title: 'Bye Hijacked AI Libraries: Offline Forensic Replay of 3 Real PyPI Attacks
  (litellm, ultralytics, num2words) With Local Rust + 4B/35B Models'
date: '2026-12-28'
source: https://dev.to/900_bytes/bye-hijacked-ai-libraries-offline-forensic-replay-of-3-real-pypi-attacks-litellm-ultralytics-4dgh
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
- '[[2026-11-19-how-to-secure-file-uploads-in-an-api-with-a-python-example]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-07-01-i-built-a-context-os-that-stops-ai-agents-from-drowning-in-your-codebase]]'
- '[[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]'
- '[[2026-07-18-one-compaction-four-actions-one-block-compaction-safety-is-a-property-of-the-pair]]'
status: unread
---

> **TL;DR:** Disclosure: I built AntiBluff (open-source Rust CLI + macOS GPUI desktop app ). This write-up walks through 3 real compromised PyPI releases, what caught each one completely offline, and one bug in my own scanner that ca…

## What’s new and why it matters
Disclosure: I built AntiBluff (open-source Rust CLI + macOS GPUI desktop app ). This write-up walks through 3 real compromised PyPI releases, what caught each one completely offline, and one bug in my own scanner that caused an early miss. When your terminal or AI coding agent runs pip install or uv add , CVE scanners only check version numbers against known advisories. Cloud package directories scan once at listing time, leaving a window where an attacker compromises a maintainer token and pushes a poisoned release. I wanted to test a workstation pre-install model: intercept the exact archive…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/900_bytes/bye-hijacked-ai-libraries-offline-forensic-replay-of-3-real-pypi-attacks-litellm-ultralytics-4dgh

## Related notes
- [[2026-11-19-how-to-secure-file-uploads-in-an-api-with-a-python-example]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-07-01-i-built-a-context-os-that-stops-ai-agents-from-drowning-in-your-codebase]]
- [[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]
- [[2026-07-18-one-compaction-four-actions-one-block-compaction-safety-is-a-property-of-the-pair]]

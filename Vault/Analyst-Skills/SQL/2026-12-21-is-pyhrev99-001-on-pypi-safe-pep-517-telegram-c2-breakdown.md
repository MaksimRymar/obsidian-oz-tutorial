---
title: Is pyhrev99 0.0.1 on PyPI safe? PEP 517 Telegram C2 Breakdown
date: '2026-12-21'
source: https://dev.to/libsentra/is-pyhrev99-001-on-pypi-safe-pep-517-telegram-c2-breakdown-3jdm
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-16-threat-advisory-malicious-pypi-packages-pyhrev99-001-and-pyhrev101-005-abuse-pep-517-backend-path-for-telegram-c2]]'
- '[[2026-02-22-day-9-secret-scout-building-a-secrets-detection-tool-for-secure-codebases]]'
- '[[2026-02-26-i-gave-an-open-source-ai-full-access-to-my-linux-terminal-and-lived-to-tell-the-tale]]'
- '[[2026-10-10-build-a-rag-pipeline-from-scratch-the-actually-simple-version]]'
- '[[2026-10-30-your-model-archive-can-carry-a-program-check-members-by-their-bytes]]'
- '[[2026-03-09-how-to-build-and-publish-a-python-package-to-pypi-with-a-real-project]]'
status: unread
---

> **TL;DR:** Is pyhrev99 0.0.1 on PyPI safe? No. On Dec 16, 2026 at 19:06:32 UTC, LibSentra inspected pkg:pypi/pyhrev99@0.0.1 (SHA-256 4d25c80fda1c4858de78f718c14d63f27953f36bd849d0d80f771bd325cf6248 , 3 files, 1.9 KB compressed / 4.…

## What’s new and why it matters
Is pyhrev99 0.0.1 on PyPI safe? No. On Dec 16, 2026 at 19:06:32 UTC, LibSentra inspected pkg:pypi/pyhrev99@0.0.1 (SHA-256 4d25c80fda1c4858de78f718c14d63f27953f36bd849d0d80f771bd325cf6248 , 3 files, 1.9 KB compressed / 4.0 KB expanded) across Static and Dynamic layers and classified it as Malicious ( Block , High confidence). Sibling release pkg:pypi/pyhrev101@0.0.5 is also confirmed Malicious. What does pyhrev99 0.0.1 execute? Rather than using a legacy setup.py script, pyhrev99/pyproject.toml:4 defines an in-tree PEP 517 backend ( backend-path = ["."] ) so Python build frontends execute local…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/libsentra/is-pyhrev99-001-on-pypi-safe-pep-517-telegram-c2-breakdown-3jdm

## Related notes
- [[2026-12-16-threat-advisory-malicious-pypi-packages-pyhrev99-001-and-pyhrev101-005-abuse-pep-517-backend-path-for-telegram-c2]]
- [[2026-02-22-day-9-secret-scout-building-a-secrets-detection-tool-for-secure-codebases]]
- [[2026-02-26-i-gave-an-open-source-ai-full-access-to-my-linux-terminal-and-lived-to-tell-the-tale]]
- [[2026-10-10-build-a-rag-pipeline-from-scratch-the-actually-simple-version]]
- [[2026-10-30-your-model-archive-can-carry-a-program-check-members-by-their-bytes]]
- [[2026-03-09-how-to-build-and-publish-a-python-package-to-pypi-with-a-real-project]]

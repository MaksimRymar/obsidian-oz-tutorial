---
title: 'Threat Advisory: Malicious PyPI Packages pyhrev99 0.0.1 and pyhrev101 0.0.5
  Abuse PEP 517 backend-path for Telegram C2'
date: '2026-12-16'
source: https://dev.to/libsentra/threat-advisory-malicious-pypi-packages-pyhrev99-001-and-pyhrev101-005-abuse-pep-517-4ckb
domain: SQL
relevance: 🟡
tags:
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-03-09-how-to-build-and-publish-a-python-package-to-pypi-with-a-real-project]]'
- '[[2026-06-22-build-a-profitable-ai-agent-with-langchain-a-step-by-step-tutorial]]'
- '[[2026-11-19-password-reset-email-backend-why-i-audit-abuse-prevention-and-expiry]]'
- '[[2026-10-06-mcp-vs-custom-rest-tooling-security-and-the-latest-mcp-architecture]]'
- '[[2026-10-29-keelyard-making-ai-coding-agents-prove-their-work]]'
- '[[2026-10-29-a-cheap-ai-agent-fixed-7-bugs-for-001-and-did-9-more-dev-tasks-total-200]]'
status: unread
---

> **TL;DR:** LibSentra's automated static and isolated dynamic analysis detected two related malicious Python packages on PyPI: pyhrev99 ( 0.0.1 ) and pyhrev101 ( 0.0.5 ). Indicators and Package Reports pyhrev99 0.0.1 : LibSentra For…

## What’s new and why it matters
LibSentra's automated static and isolated dynamic analysis detected two related malicious Python packages on PyPI: pyhrev99 ( 0.0.1 ) and pyhrev101 ( 0.0.5 ). Indicators and Package Reports pyhrev99 0.0.1 : LibSentra Forensic Report (SHA-256: 4d25c80fda1c4858de78f718c14d63f27953f36bd849d0d80f771bd325cf6248 , 3 files / 1.9 KB, analyzed 2026-12-16 19:06:32 UTC ) pyhrev101 0.0.5 : LibSentra Forensic Report Technical Mechanism PEP 517 build-time hook : pyproject.toml:4 declares backend-path = ["."] to route package build execution through an in-tree custom backend ( hook.py ), executing code durin…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/libsentra/threat-advisory-malicious-pypi-packages-pyhrev99-001-and-pyhrev101-005-abuse-pep-517-4ckb

## Related notes
- [[2026-03-09-how-to-build-and-publish-a-python-package-to-pypi-with-a-real-project]]
- [[2026-06-22-build-a-profitable-ai-agent-with-langchain-a-step-by-step-tutorial]]
- [[2026-11-19-password-reset-email-backend-why-i-audit-abuse-prevention-and-expiry]]
- [[2026-10-06-mcp-vs-custom-rest-tooling-security-and-the-latest-mcp-architecture]]
- [[2026-10-29-keelyard-making-ai-coding-agents-prove-their-work]]
- [[2026-10-29-a-cheap-ai-agent-fixed-7-bugs-for-001-and-did-9-more-dev-tasks-total-200]]

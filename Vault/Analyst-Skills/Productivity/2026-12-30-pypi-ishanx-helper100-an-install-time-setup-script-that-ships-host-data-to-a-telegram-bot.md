---
title: 'PyPI ishanx-helper@1.0.0: an install-time setup script that ships host data
  to a Telegram bot'
date: '2026-12-30'
source: https://dev.to/libsentra/pypi-ishanx-helper100-an-install-time-setup-script-that-ships-host-data-to-a-telegram-bot-o49
domain: Productivity
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#feature'
- '#library'
- '#productivity'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]'
- '[[2026-10-26-litellm-11070-was-malware-a-5-minute-check-for-ai-developers-and-the-one-line-setting-that-would-have-skipped-it]]'
- '[[2026-08-05-reconstructing-wallet-journeys-across-dex-frontends-one-chain-at-a-time]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]'
status: unread
---

> **TL;DR:** A PyPI source distribution named ishanx-helper , version 1.0.0 , runs an exfiltration payload from its setup.py at install time. The package has no README, no description, no author metadata and no license. This post wal…

## What’s new and why it matters
A PyPI source distribution named ishanx-helper , version 1.0.0 , runs an exfiltration payload from its setup.py at install time. The package has no README, no description, no author metadata and no license. This post walks through what the code does, what was verified and by whom, and how to check and clean up an affected environment. Full evidence is on the LibSentra report page for this version. The short version ishanx-helper-1.0.0/setup.py runs when the sdist is installed with pip install , before any project code is imported. It stores a Telegram bot token and a chat_id base64-encoded and…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/libsentra/pypi-ishanx-helper100-an-install-time-setup-script-that-ships-host-data-to-a-telegram-bot-o49

## Related notes
- [[2026-10-17-check-that-a-package-exists-before-your-ai-agent-installs-it]]
- [[2026-10-26-litellm-11070-was-malware-a-5-minute-check-for-ai-developers-and-the-one-line-setting-that-would-have-skipped-it]]
- [[2026-08-05-reconstructing-wallet-journeys-across-dex-frontends-one-chain-at-a-time]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-31-i-left-an-ai-agent-running-unattended-for-a-day-here-is-everything-that-broke]]

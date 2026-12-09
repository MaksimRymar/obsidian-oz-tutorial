---
title: Turning Off shell=True in Our AI Command Runner Took More Than One Line
date: '2026-12-09'
source: https://dev.to/lastbrowser/turning-off-shelltrue-in-our-ai-command-runner-took-more-than-one-line-gm9
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-08-02-how-i-built-relay-an-ast-based-latency-auditor-for-python-ai-agents]]'
- '[[2026-05-02-uncovering-8-indexeddb-data-loss-after-browser-crashes-with-playwright]]'
- '[[2026-09-08-give-the-model-one-json-job-run-everything-else-yourself]]'
status: unread
---

> **TL;DR:** An AI agent that runs terminal commands for you has to hand a string to the operating system at some point. In our Sidekick dashboard that hand-off was one line of Python: process = subprocess . Popen ( command , shell =…

## What’s new and why it matters
An AI agent that runs terminal commands for you has to hand a string to the operating system at some point. In our Sidekick dashboard that hand-off was one line of Python: process = subprocess . Popen ( command , shell = True , stdout = subprocess . PIPE , stderr = subprocess . STDOUT , cwd = session [ "workdir" ] , text = True , ) command came from a language model. The model turned a request like "show me what changed in this repo" into a list of commands, and we passed each one to a shell. During a hardening pass for our 0.1.60 release we decided that had to go. The fix looked like a one-wo…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/lastbrowser/turning-off-shelltrue-in-our-ai-command-runner-took-more-than-one-line-gm9

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-08-02-how-i-built-relay-an-ast-based-latency-auditor-for-python-ai-agents]]
- [[2026-05-02-uncovering-8-indexeddb-data-loss-after-browser-crashes-with-playwright]]
- [[2026-09-08-give-the-model-one-json-job-run-everything-else-yourself]]

---
title: Where did my Claude Code usage go? Finding prompt-cache rebuilds in your own
  transcripts
date: '2026-11-29'
source: https://dev.to/jalnanco/where-did-my-claude-code-usage-go-finding-prompt-cache-rebuilds-in-your-own-transcripts-2p6i
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-04-03-i-got-tired-of-watching-my-terminal-so-i-built-guga]]'
- '[[2026-05-08-from-2-hours-to-3-minutes-eliminating-missed-tests-in-ai-memory-consistency-testing]]'
status: unread
---

> **TL;DR:** The scripts are in https://github.com/jalnanco/claude-cache-audit ( cache_audit.py , make_fake_logs.py , test_cache_audit.py , check.sh ). A question that keeps coming up in r/ClaudeCode: "I barely did anything and burne…

## What’s new and why it matters
The scripts are in https://github.com/jalnanco/claude-cache-audit ( cache_audit.py , make_fake_logs.py , test_cache_audit.py , check.sh ). A question that keeps coming up in r/ClaudeCode: "I barely did anything and burned X% of my weekly limit." Often the work itself was small and the prompt cache got rebuilt. A rebuild bills the whole conversation again at write price instead of read price. This exercise uses fake transcripts, so anyone can run it and get the same numbers. Then you point the same script at your own ~/.claude/projects/ folder. Needs Python 3.9+ and nothing else. The usage bloc…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jalnanco/where-did-my-claude-code-usage-go-finding-prompt-cache-rebuilds-in-your-own-transcripts-2p6i

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-04-03-i-got-tired-of-watching-my-terminal-so-i-built-guga]]
- [[2026-05-08-from-2-hours-to-3-minutes-eliminating-missed-tests-in-ai-memory-consistency-testing]]

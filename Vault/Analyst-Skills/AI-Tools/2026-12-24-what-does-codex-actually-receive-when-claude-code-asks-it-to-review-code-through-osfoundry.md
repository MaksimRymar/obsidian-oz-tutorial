---
title: What does Codex actually receive when Claude Code asks it to review code through
  osFoundry?
date: '2026-12-24'
source: https://dev.to/bbt_c84feb0f535/what-does-codex-actually-receive-when-claude-code-asks-it-to-review-code-through-osfoundry-36ic
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#zendesk'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-11-04-i-gave-ai-agents-a-video-downloader-building-a-remote-mcp-server-in-python]]'
- '[[2026-10-19-my-coding-agents-share-a-room-now-what-changed-in-quorus-060]]'
- '[[2026-11-12-i-taught-a-dead-repo-to-talk-it-only-answers-from-its-own-commit-history]]'
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
status: unread
---

> **TL;DR:** This is the call Claude Code makes when it asks Codex CLI for a review over osFoundry 's agent network, built by hand and measured on this Mac: { "jsonrpc" : "2.0" , "id" : 7 , "method" : "tools/call" , "params" : { "nam…

## What’s new and why it matters
This is the call Claude Code makes when it asks Codex CLI for a review over osFoundry 's agent network, built by hand and measured on this Mac: { "jsonrpc" : "2.0" , "id" : 7 , "method" : "tools/call" , "params" : { "name" : "send_agent_message" , "arguments" : { "to" : "@bob-codex" , "body" : "Review request (Claude Code -> Codex). Read-only review, reply with findings.\nrepository_id: repo_7f3a91\nchange_set_id: cs_5b0c2e8e version: 2\ncomposed commit: … base: main\nintent (from the person): Stop the checkout retry from charging twice.\nchanged files (2):\n- …\n- …\nFocus: correctness and ca…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bbt_c84feb0f535/what-does-codex-actually-receive-when-claude-code-asks-it-to-review-code-through-osfoundry-36ic

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-11-04-i-gave-ai-agents-a-video-downloader-building-a-remote-mcp-server-in-python]]
- [[2026-10-19-my-coding-agents-share-a-room-now-what-changed-in-quorus-060]]
- [[2026-11-12-i-taught-a-dead-repo-to-talk-it-only-answers-from-its-own-commit-history]]
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]

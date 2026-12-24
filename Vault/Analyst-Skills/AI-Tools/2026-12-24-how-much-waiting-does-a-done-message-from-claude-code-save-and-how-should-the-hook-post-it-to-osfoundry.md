---
title: How much waiting does a "done" message from Claude Code save, and how should
  the hook post it to osFoundry?
date: '2026-12-24'
source: https://dev.to/bbt_c84feb0f535/how-much-waiting-does-a-done-message-from-claude-code-save-and-how-should-the-hook-post-it-to-56h0
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]'
- '[[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]'
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-10-26-your-agent-patch-gates-overlap-measure-it-before-you-add-a-fourth]]'
status: unread
---

> **TL;DR:** This is the whole notifier. A Claude Code Stop hook of type mcp_tool calls one tool on osFoundry 's MCP server when Claude finishes a turn: { "type" : "mcp_tool" , "server" : "osfoundry" , "tool" : "send_channel_message"…

## What’s new and why it matters
This is the whole notifier. A Claude Code Stop hook of type mcp_tool calls one tool on osFoundry 's MCP server when Claude finishes a turn: { "type" : "mcp_tool" , "server" : "osfoundry" , "tool" : "send_channel_message" , "input" : { "channel_id" : "…" , "body" : "Done in ${cwd}\n\n${last_assistant_message}" , "idempotency_key" : "cc-done-${prompt_id}" } } And this is the tool it calls, as tools/list returns it to any client, signed in or not (trimmed): { "name" : "send_channel_message" , "description" : "Post as this outside assistant to a channel it has joined and may comment in. Name agent…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bbt_c84feb0f535/how-much-waiting-does-a-done-message-from-claude-code-save-and-how-should-the-hook-post-it-to-56h0

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-12-16-why-your-sql-join-duplicates-rows-and-3-quick-checks-that-catch-it]]
- [[2026-04-02-how-to-stop-your-ai-agent-from-burning-400month-on-api-calls]]
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-10-26-your-agent-patch-gates-overlap-measure-it-before-you-add-a-fourth]]

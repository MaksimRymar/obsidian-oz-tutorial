---
title: When Claude Code moves cards on an osFoundry Board while you drag panels, how
  often does its write bounce?
date: '2026-12-24'
source: https://dev.to/bbt_c84feb0f535/when-claude-code-moves-cards-on-an-osfoundry-board-while-you-drag-panels-how-often-does-its-write-24bg
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#presentations'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]'
- '[[2026-07-15-i-built-with-both-apis-as-a-bootcamp-grad-heres-what-actually-matters]]'
- '[[2026-09-12-tenant-offboarding-revoke-the-key-delete-the-user-verify-and-log-1-audit-line]]'
- '[[2026-05-25-i-added-mcp-support-to-my-saas-in-an-afternoon-heres-the-whole-thing]]'
status: unread
---

> **TL;DR:** This is the call a coding agent makes to move one card on a progress board in an osFoundry Note, as tools/list describes it to any client, signed in or not (trimmed): { "name" : "edit_note_tab" , "description" : "Use an…

## What’s new and why it matters
This is the call a coding agent makes to move one card on a progress board in an osFoundry Note, as tools/list describes it to any client, signed in or not (trimmed): { "name" : "edit_note_tab" , "description" : "Use an exact tab ID and version from read_note_tab. Use replace_text for Note/Markdown, slide_add or slides_add_outline for Slides, sheet_set_range for Sheet, or replace_tab_data for supported content tabs. File and Source attachments cannot be edited through this tool. A repeated idempotency key returns the first result." , "inputSchema" : { "properties" : { "note_id" : { "type" : "s…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bbt_c84feb0f535/when-claude-code-moves-cards-on-an-osfoundry-board-while-you-drag-panels-how-often-does-its-write-24bg

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]
- [[2026-07-15-i-built-with-both-apis-as-a-bootcamp-grad-heres-what-actually-matters]]
- [[2026-09-12-tenant-offboarding-revoke-the-key-delete-the-user-verify-and-log-1-audit-line]]
- [[2026-05-25-i-added-mcp-support-to-my-saas-in-an-afternoon-heres-the-whole-thing]]

---
title: A code graph got my AI agent 9.5 points more cross-file code right. It started
  with 12 broken merges.
date: '2026-12-15'
source: https://dev.to/mohith/a-code-graph-got-my-ai-agent-95-points-more-cross-file-code-right-it-started-with-12-broken-5314
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-10-07-a-terminal-bench-task-frontier-agents-could-not-pass]]'
status: unread
---

> **TL;DR:** Another team renames strip_tags() to remove_tags() . On my branch, the agent adds text_preview() and calls the old name. Git merges the branches without a conflict. Django raises NameError: name 'strip_tags' is not defin…

## What’s new and why it matters
Another team renames strip_tags() to remove_tags() . On my branch, the agent adds text_preview() and calls the old name. Git merges the branches without a conflict. Django raises NameError: name 'strip_tags' is not defined . I staged that collision in Django using a task from STALE. The detail that bothers me is in the ticket itself. It told the agent to reuse strip_tags . I built HeadsUp on SelfGraph and HydraDB so coding agents can see which definitions they depend on and which open PRs are changing them. I tested those two jobs separately. 38 more correct completions at the same token budge…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/mohith/a-code-graph-got-my-ai-agent-95-points-more-cross-file-code-right-it-started-with-12-broken-5314

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-10-07-a-terminal-bench-task-frontier-agents-could-not-pass]]

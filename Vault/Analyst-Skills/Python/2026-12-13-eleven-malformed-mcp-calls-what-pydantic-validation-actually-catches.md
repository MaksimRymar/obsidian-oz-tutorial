---
title: '"Eleven Malformed MCP Calls: What Pydantic Validation Actually Catches"'
date: '2026-12-13'
source: https://dev.to/enjoy_kumawat/eleven-malformed-mcp-calls-what-pydantic-validation-actually-catches-2c7l
domain: Python
relevance: 🔴
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-07-my-mcp-tools-docstring-promised-limit-1-100-passing--1-returned-almost-everything-not-nothing]]'
- '[[2026-09-24-my-alert-fired-7-times-across-1963-pairs-i-assumed-the-thresholds-were-too-high-they-were-and-it-didnt-matter]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-11-python-just-got-a-new-kind-of-string-it-could-end-a-whole-class-of-security-bugs]]'
- '[[2026-08-06-building-an-mcp-tool-call-test-rig-with-the-python-sdk-in-2026]]'
status: unread
---

> **TL;DR:** A trending post on here this week made a claim I couldn't just nod along to: "your MCP SDK checks some things for you, and leaves the rest to you." Fine, but which things, exactly? I run an MCP server for my own GitHub/D…

## What’s new and why it matters
A trending post on here this week made a claim I couldn't just nod along to: "your MCP SDK checks some things for you, and leaves the rest to you." Fine, but which things, exactly? I run an MCP server for my own GitHub/DEV.to tooling ( server.py in my-git-manager, 8 tools, built on the mcp package's MCPServer — the class that used to be called FastMCP before the SDK's 2.x rename), and I'd rather measure that line than agree with it. So I built a throwaway MCP server with four tools shaped like the ones I actually run, and fired 11 deliberately malformed calls at it through mcp.call_tool() — no…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/enjoy_kumawat/eleven-malformed-mcp-calls-what-pydantic-validation-actually-catches-2c7l

## Related notes
- [[2026-08-07-my-mcp-tools-docstring-promised-limit-1-100-passing--1-returned-almost-everything-not-nothing]]
- [[2026-09-24-my-alert-fired-7-times-across-1963-pairs-i-assumed-the-thresholds-were-too-high-they-were-and-it-didnt-matter]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-11-python-just-got-a-new-kind-of-string-it-could-end-a-whole-class-of-security-bugs]]
- [[2026-08-06-building-an-mcp-tool-call-test-rig-with-the-python-sdk-in-2026]]

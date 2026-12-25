---
title: Why Running a Local Obsidian RAG MCP Server Across Multiple AI Agents Froze
  My PC (And How a Shared FastMCP + Qdrant Daemon Fixed It)
date: '2026-12-25'
source: https://dev.to/goodongwoo/why-running-a-local-obsidian-rag-mcp-server-across-multiple-ai-agents-froze-my-pc-and-how-a-shared-n8e
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-03-02-your-ai-forgot-everything-you-told-it-yesterday-mine-didnt]]'
- '[[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]'
- '[[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]'
- '[[2026-07-16-switch-ai-models-without-rewriting-your-openai-sdk-integration]]'
- '[[2026-09-27-production-grade-ai-systems-5-architectural-shifts-from-prototype-to-scale]]'
status: unread
---

> **TL;DR:** TL;DR Obsidian Knowledge MCP ( obsidian-knowledge-mcp ) is a 100% local, privacy-preserving RAG and hybrid retrieval MCP server for Obsidian Vaults—built specifically for dense semantic search + native BM25 + Cross-Encod…

## What’s new and why it matters
TL;DR Obsidian Knowledge MCP ( obsidian-knowledge-mcp ) is a 100% local, privacy-preserving RAG and hybrid retrieval MCP server for Obsidian Vaults—built specifically for dense semantic search + native BM25 + Cross-Encoder re-ranking , not basic Markdown file CRUD. Instead of spawning duplicate multi-gigabyte ML processes per AI client, it runs one shared local HTTP daemon ( :28765 ) behind lightweight ~15 MB stdio proxies for Claude Code , OpenAI Codex , Cursor , Antigravity , and direct CLI shells. GitHub: https://github.com/GooDongWoo/obsidian-knowledge-mcp PyPI: https://pypi.org/project/ob…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/goodongwoo/why-running-a-local-obsidian-rag-mcp-server-across-multiple-ai-agents-froze-my-pc-and-how-a-shared-n8e

## Related notes
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-03-02-your-ai-forgot-everything-you-told-it-yesterday-mine-didnt]]
- [[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]
- [[2026-11-30-pgvector-in-practice-cosine-distance-an-hnsw-index-and-checking-recall]]
- [[2026-07-16-switch-ai-models-without-rewriting-your-openai-sdk-integration]]
- [[2026-09-27-production-grade-ai-systems-5-architectural-shifts-from-prototype-to-scale]]

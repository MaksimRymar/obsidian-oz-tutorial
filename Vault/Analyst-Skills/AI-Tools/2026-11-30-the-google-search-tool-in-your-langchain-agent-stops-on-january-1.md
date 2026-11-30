---
title: The Google search tool in your LangChain agent stops on January 1
date: '2026-11-30'
source: https://dev.to/serpbit/the-google-search-tool-in-your-langchain-agent-stops-on-january-1-d7g
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#tool'
related:
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-22-our-product-search-only-returns-rows-the-scanner-can-actually-answer-for]]'
- '[[2026-03-13-you-dont-need-a-framework-building-reliable-ai-agents-from-first-principles]]'
- '[[2026-09-23-one-real-scan-counts-a-hundred-ranking-a-curation-queue-by-your-own-users]]'
- '[[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]'
status: unread
---

> **TL;DR:** I work on Serpbit , and this post ends with something we built. The first half holds whichever way you go. If your agent searches Google through LangChain or LlamaIndex, it almost certainly does it through Google's Custo…

## What’s new and why it matters
I work on Serpbit , and this post ends with something we built. The first half holds whichever way you go. If your agent searches Google through LangChain or LlamaIndex, it almost certainly does it through Google's Custom Search JSON API. That covers GoogleSearchAPIWrapper in LangChain, GoogleSearchToolSpec in LlamaIndex and GoogleCustomSearch in LangChain.js. All three are thin layers over that API, and all three need a search engine id ( cx ), which only Custom Search has. Google has closed that API to new customers. On January 1, 2027 it stops searching the whole web for everyone else too,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/serpbit/the-google-search-tool-in-your-langchain-agent-stops-on-january-1-d7g

## Related notes
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-22-our-product-search-only-returns-rows-the-scanner-can-actually-answer-for]]
- [[2026-03-13-you-dont-need-a-framework-building-reliable-ai-agents-from-first-principles]]
- [[2026-09-23-one-real-scan-counts-a-hundred-ranking-a-curation-queue-by-your-own-users]]
- [[2026-10-06-a-new-campaigns-first-results-cost-zero-api-quota-because-postgres-already-has-the-titles]]

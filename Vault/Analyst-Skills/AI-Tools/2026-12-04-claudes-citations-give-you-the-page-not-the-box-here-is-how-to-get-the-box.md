---
title: Claude's citations give you the page, not the box. Here is how to get the box
date: '2026-12-04'
source: https://dev.to/arpitpatel25/claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box-4ama
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]'
- '[[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]'
status: unread
---

> **TL;DR:** Claude can tell you which page a claim came from. It cannot tell you where on the page. If you turn on citations for a PDF, each one comes back as a page_location : a start page (from 1), an end page (exclusive) and the…

## What’s new and why it matters
Claude can tell you which page a claim came from. It cannot tell you where on the page. If you turn on citations for a PDF, each one comes back as a page_location : a start page (from 1), an end page (exclusive) and the quoted text. No coordinates. Anthropic's docs also say two things that bite in production: a scanned PDF with no text layer cannot be cited at all, and citations cannot be combined with structured outputs. For a review screen you want a rectangle to highlight. You already have what you need to find it: the page and the text. import pymupdf # pip install pymupdf def box_for ( pd…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/arpitpatel25/claudes-citations-give-you-the-page-not-the-box-here-is-how-to-get-the-box-4ama

## Related notes
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-10-26-how-to-check-your-ais-data-answers-evals-for-each-stage]]
- [[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]

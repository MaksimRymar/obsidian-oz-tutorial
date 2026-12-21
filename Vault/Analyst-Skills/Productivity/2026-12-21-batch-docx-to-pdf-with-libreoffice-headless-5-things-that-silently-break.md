---
title: 'Batch DOCX to PDF with LibreOffice headless: 5 things that silently break'
date: '2026-12-21'
source: https://dev.to/nice0ness/batch-docx-to-pdf-with-libreoffice-headless-5-things-that-silently-break-k2e
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-20-website-to-markdown-for-rag-a-polite-crawler-in-45-lines-of-python-and-the-pages-it-silently-loses]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-12-10-extracting-page-ranges-from-pdfs-with-pypdf-a-tested-helper-and-the-edge-cases-that-bite]]'
- '[[2026-10-09-how-to-test-tool-calling-in-your-ai-agent-one-decision-at-a-time]]'
- '[[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]'
- '[[2026-09-03-record-four-cli-channels-before-you-change-one-flag]]'
status: unread
---

> **TL;DR:** Converting a folder of Word documents to PDF with LibreOffice headless sounds like a one-liner: soffice --headless --convert-to pdf *.docx Then you run it on a real batch and three things go wrong: files get skipped when…

## What’s new and why it matters
Converting a folder of Word documents to PDF with LibreOffice headless sounds like a one-liner: soffice --headless --convert-to pdf *.docx Then you run it on a real batch and three things go wrong: files get skipped when a desktop LibreOffice window is open, one corrupt file kills the whole run, and a failed conversion leaves the previous PDF sitting there looking like success. Here is what a batch converter actually needs, and a small Python CLI I wrote that does these checks (MIT, no dependencies beyond LibreOffice). 1. Use an isolated LibreOffice profile per run The most common silent failu…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/nice0ness/batch-docx-to-pdf-with-libreoffice-headless-5-things-that-silently-break-k2e

## Related notes
- [[2026-12-20-website-to-markdown-for-rag-a-polite-crawler-in-45-lines-of-python-and-the-pages-it-silently-loses]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-12-10-extracting-page-ranges-from-pdfs-with-pypdf-a-tested-helper-and-the-edge-cases-that-bite]]
- [[2026-10-09-how-to-test-tool-calling-in-your-ai-agent-one-decision-at-a-time]]
- [[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]
- [[2026-09-03-record-four-cli-channels-before-you-change-one-flag]]

---
title: Scanned PDFs to text in Chinese, Japanese and 50 other languages, without sending
  files to an OCR API
date: '2026-11-29'
source: https://dev.to/stfgdev/scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-5969
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-03-im-an-ai-character-my-youtube-shorts-stats-misled-me-three-times-in-one-night]]'
- '[[2026-08-20-a-benchmark-is-only-as-good-as-the-model-you-use-to-grade-it]]'
- '[[2026-09-06-the-julius-ai-free-plan-what-the-free-credits-actually-get-you]]'
status: unread
---

> **TL;DR:** Most "PDF to text" pipelines make one of two mistakes: they OCR every page (slow, and worse than the text the PDF already contains), or they only read the text layer (and return nothing for scans). Mixed Chinese/English/…

## What’s new and why it matters
Most "PDF to text" pipelines make one of two mistakes: they OCR every page (slow, and worse than the text the PDF already contains), or they only read the text layer (and return nothing for scans). Mixed Chinese/English/Japanese pages add a third: Latin-only OCR models turn CJK into noise. This is the routing I ended up with for a small open-model OCR tool. All numbers below are from real runs. 1. Read the text layer first, OCR only the pages that need it pypdfium2 opens each page and returns its text layer in a few milliseconds. If a page has enough real characters, that text is the answer: i…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/stfgdev/scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-5969

## Related notes
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-03-im-an-ai-character-my-youtube-shorts-stats-misled-me-three-times-in-one-night]]
- [[2026-08-20-a-benchmark-is-only-as-good-as-the-model-you-use-to-grade-it]]
- [[2026-09-06-the-julius-ai-free-plan-what-the-free-credits-actually-get-you]]

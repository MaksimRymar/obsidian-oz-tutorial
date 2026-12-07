---
title: fastsimdjson 2.2.0 decompresses multi-frame zstd on many threads
date: '2026-12-07'
source: https://dev.to/yasha1971coder/fastsimdjson-220-decompresses-multi-frame-zstd-on-many-threads-32d9
domain: Productivity
relevance: 🔴
tags:
- '#feature'
- '#library'
- '#productivity'
- '#tool'
related:
- '[[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]'
- '[[2026-10-29-learning-langchain-by-building-7-tiny-examples-from-chat-models-to-rag]]'
- '[[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-08-30-when-to-index-a-table-a-practical-guide-for-analysts]]'
- '[[2026-11-08-sqlmap-in-15-minutes-from-first-request-to-extracted-data-in-a-lab]]'
status: unread
---

> **TL;DR:** // Detect dark theme var iframe = document.getElementById('tweet-2129589038055080146-306'); if (document.body.className.includes('dark-theme')) { iframe.src = "https://platform.twitter.com/embed/Tweet.html?id=21295890380…

## What’s new and why it matters
// Detect dark theme var iframe = document.getElementById('tweet-2129589038055080146-306'); if (document.body.className.includes('dark-theme')) { iframe.src = "https://platform.twitter.com/embed/Tweet.html?id=2129589038055080146&theme=dark" } Daniel Lemire released fastsimdjson 2.2.0 on December 6. Every entry point now accepts gzip and zstd input, recognized from the first bytes. What changed for compressed data, per the project page: A zstd file made of many frames is decompressed on many threads, each frame straight into its place when the frame records its size. A gzip stream, or a zstd fi…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/yasha1971coder/fastsimdjson-220-decompresses-multi-frame-zstd-on-many-threads-32d9

## Related notes
- [[2026-08-31-running-total-in-sql-the-window-frame-that-decides-the-answer]]
- [[2026-10-29-learning-langchain-by-building-7-tiny-examples-from-chat-models-to-rag]]
- [[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-08-30-when-to-index-a-table-a-practical-guide-for-analysts]]
- [[2026-11-08-sqlmap-in-15-minutes-from-first-request-to-extracted-data-in-a-lab]]

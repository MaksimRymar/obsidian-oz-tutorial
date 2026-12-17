---
title: How to Chunk PDFs and Web Pages for RAG Without Cutting Tables in Half (Header
  Rows Repeated, Heading Paths, Exact Tokens)
date: '2026-12-17'
source: https://dev.to/andrewaidurham/how-to-chunk-pdfs-and-web-pages-for-rag-without-cutting-tables-in-half-header-rows-repeated-2fpm
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-21-pdf-to-clean-markdown-for-rag-chunking-ready-text-from-pdfs-word-and-scanned-files]]'
- '[[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-11-23-chunking-for-rag-without-losing-the-page-number-per-page-chunks-in-postgresql]]'
- '[[2026-11-08-48-hour-field-notes-same-prompt-two-json-shapes-and-a-validator-that-passed-both]]'
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
status: unread
---

> **TL;DR:** If you've built a RAG pipeline on real documents, you have probably seen this in your vector store: | 40,232 | 0.11% | 12.1% | 474,712.68 | 0.08 | 1 | 0.3% | 1 | 0.95% | | Total | Canada | 36,991,981 | 100% | 5.2% | ...…

## What’s new and why it matters
If you've built a RAG pipeline on real documents, you have probably seen this in your vector store: | 40,232 | 0.11% | 12.1% | 474,712.68 | 0.08 | 1 | 0.3% | 1 | 0.95% | | Total | Canada | 36,991,981 | 100% | 5.2% | ... That is a real chunk. A text splitter cut a population table in the middle of a row, and the second half of the table landed in a chunk with no column names. Ask your chatbot "what share of seats does Nunavut have?" and the retriever finds numbers with no labels. The same thing happens to pricing tables, rate tables, spec sheets and code samples. Two posts on the n8n community…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/andrewaidurham/how-to-chunk-pdfs-and-web-pages-for-rag-without-cutting-tables-in-half-header-rows-repeated-2fpm

## Related notes
- [[2026-10-21-pdf-to-clean-markdown-for-rag-chunking-ready-text-from-pdfs-word-and-scanned-files]]
- [[2026-11-19-no-otodom-api-warsaw-flat-prices-per-m-by-district-with-python]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-11-23-chunking-for-rag-without-losing-the-page-number-per-page-chunks-in-postgresql]]
- [[2026-11-08-48-hour-field-notes-same-prompt-two-json-shapes-and-a-validator-that-passed-both]]
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]

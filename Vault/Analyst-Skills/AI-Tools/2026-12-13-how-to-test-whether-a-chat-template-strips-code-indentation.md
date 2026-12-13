---
title: How to Test Whether a Chat Template Strips Code Indentation
date: '2026-12-13'
source: https://dev.to/jackm-singularity/how-to-test-whether-a-chat-template-strips-code-indentation-290c
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]'
- '[[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]'
- '[[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]'
- '[[2026-10-13-fix-http-429-in-python-requests-without-retrying-post-by-accident]]'
- '[[2026-08-11-a-simple-openai-compatible-python-backend-api-for-prompt-to-image-marketing-assets]]'
- '[[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]'
status: unread
---

> **TL;DR:** A developer selects one line in a Makefile and asks a coding assistant why the build fails. The difference between the working line and the broken one is a tab. In a test with a published Llama 3 chat template, both sele…

## What’s new and why it matters
A developer selects one line in a Makefile and asks a coding assistant why the build fails. The difference between the working line and the broken one is a tab. In a test with a published Llama 3 chat template, both selections reached the model as exactly the same 25 token IDs. The assistant had already lost the evidence it needed to answer. You can test for this kind of chat template whitespace loss without downloading model weights. Start with two inputs that a real tool treats differently. Send each through the same chat formatter, inspect the rendered strings, then compare the full token s…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/jackm-singularity/how-to-test-whether-a-chat-template-strips-code-indentation-290c

## Related notes
- [[2026-09-30-a-stored-procedure-can-compile-and-still-change-its-meaning]]
- [[2026-10-11-your-chatgpt-api-bill-is-high-because-your-prompts-are-bloated-heres-a-free-checklist-to-fix-it]]
- [[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]
- [[2026-10-13-fix-http-429-in-python-requests-without-retrying-post-by-accident]]
- [[2026-08-11-a-simple-openai-compatible-python-backend-api-for-prompt-to-image-marketing-assets]]
- [[2026-10-27-48-hour-field-notes-my-prompt-budget-was-in-characters-and-the-overflow-never-raised]]

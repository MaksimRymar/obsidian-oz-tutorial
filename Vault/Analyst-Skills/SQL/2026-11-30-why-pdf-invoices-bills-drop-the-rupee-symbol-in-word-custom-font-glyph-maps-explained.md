---
title: Why PDF Invoices & Bills Drop the Rupee Symbol (₹) in Word — Custom Font Glyph
  Maps Explained
date: '2026-11-30'
source: https://dev.to/vaibhav_srivastava_f543ba/why-pdf-invoices-bills-drop-the-rupee-symbol-in-word-custom-font-glyph-maps-explained-2fl6
domain: SQL
relevance: 🔴
tags:
- '#sql'
- '#tool'
- '#tutorial'
- '#zendesk'
related:
- '[[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]'
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-10-19-how-to-remove-duplicate-lines-from-a-text-file-using-python-without-changing-their-order]]'
- '[[2026-10-24-pdfua-the-verapdf-failures-you-can-fix-with-30-lines-of-pikepdf-measured-on-24-files]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-03-01-stop-manually-entering-medical-data-how-to-automate-pdf-lab-reports-with-layoutparser-ocr]]'
status: unread
---

> **TL;DR:** If you have ever converted an Indian telecom bill, GST invoice, or bank statement from PDF into Microsoft Word ( .docx ) and noticed every ₹ symbol turned into a stray backtick ( ` ) or vanished completely, you are not h…

## What’s new and why it matters
If you have ever converted an Indian telecom bill, GST invoice, or bank statement from PDF into Microsoft Word ( .docx ) and noticed every ₹ symbol turned into a stray backtick ( ` ) or vanished completely, you are not hitting a random OCR glitch. You are hitting a legacy PDF font encoding quirk. 1. Why ₹ Becomes ` or Disappears in Converted Word Files Many enterprise billing engines, accounting tools, and older report generators still embed single-purpose Rupee fonts (such as Rupee_Foradian or custom subset fonts like RonBscRg / RonBscBld ). Instead of encoding the Indian Rupee Sign at its st…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/vaibhav_srivastava_f543ba/why-pdf-invoices-bills-drop-the-rupee-symbol-in-word-custom-font-glyph-maps-explained-2fl6

## Related notes
- [[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-10-19-how-to-remove-duplicate-lines-from-a-text-file-using-python-without-changing-their-order]]
- [[2026-10-24-pdfua-the-verapdf-failures-you-can-fix-with-30-lines-of-pikepdf-measured-on-24-files]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-03-01-stop-manually-entering-medical-data-how-to-automate-pdf-lab-reports-with-layoutparser-ocr]]

---
title: 'A file copy can look identical and still differ: a tiny SHA-256 test'
date: '2026-12-27'
source: https://dev.to/readnestly/a-file-copy-can-look-identical-and-still-differ-a-tiny-sha-256-test-3o57
domain: SQL
relevance: 🔴
tags:
- '#feature'
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-06-a-select-only-prompt-is-not-a-sandbox-bounding-agent-generated-sql]]'
- '[[2026-08-17-test-the-ai-generated-test-in-a-throwaway-two-version-server]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-10-15-pcad-31-02-in-code-validation-checks-and-safe-sqlite3-queries-behind-30-of-the-48-items]]'
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
status: unread
---

> **TL;DR:** A backup can look intact in a file manager even when its contents are different. Size, name and modification date alone are not an integrity check. A checksum gives you one more test before you trust a copy. Here is a sm…

## What’s new and why it matters
A backup can look intact in a file manager even when its contents are different. Size, name and modification date alone are not an integrity check. A checksum gives you one more test before you trust a copy. Here is a small, dependency-free Python experiment. It creates two temporary files containing synthetic data , compares their SHA-256 hashes, then deliberately alters only the temporary copy. from hashlib import sha256 from pathlib import Path from shutil import copyfile from tempfile import TemporaryDirectory def checksum ( path ) : digest = sha256 ( ) with path . open ( "rb" ) as stream…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/readnestly/a-file-copy-can-look-identical-and-still-differ-a-tiny-sha-256-test-3o57

## Related notes
- [[2026-08-06-a-select-only-prompt-is-not-a-sandbox-bounding-agent-generated-sql]]
- [[2026-08-17-test-the-ai-generated-test-in-a-throwaway-two-version-server]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-10-15-pcad-31-02-in-code-validation-checks-and-safe-sqlite3-queries-behind-30-of-the-48-items]]
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]

---
title: 'Your S3 Bill Is Mostly Egress: When R2 or Backblaze B2 Is Worth the Migration'
date: '2026-12-28'
source: https://dev.to/libme/your-s3-bill-is-mostly-egress-when-r2-or-backblaze-b2-is-worth-the-migration-d0l
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]'
- '[[2026-10-22-how-to-get-the-full-wayback-machine-history-of-any-website-no-code-or-python]]'
- '[[2026-12-19-how-to-estimate-web-scraping-api-costs-credit-multipliers-vs-pay-per-request-and-pay-per-gb]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-08-azure-sql-database-vs-sql-server-on-azure-vm-cost-comparison-2026]]'
status: unread
---

> **TL;DR:** If your object storage bill is dominated by a "Data Transfer Out" line rather than storage itself, moving to an S3-compatible store with free or heavily discounted egress (Cloudflare R2, Backblaze B2) can cut the bill sh…

## What’s new and why it matters
If your object storage bill is dominated by a "Data Transfer Out" line rather than storage itself, moving to an S3-compatible store with free or heavily discounted egress (Cloudflare R2, Backblaze B2) can cut the bill sharply. But only if downloads are what you pay for, and only if you can tolerate a second vendor. If storage or request counts dominate, migrating buys you almost nothing. This post shows how to find out which case you are in before you touch any data. Pricing models are described below, not exact rates. Check each vendor's pricing page before deciding, because rates and free ti…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/libme/your-s3-bill-is-mostly-egress-when-r2-or-backblaze-b2-is-worth-the-migration-d0l

## Related notes
- [[2026-09-04-i-built-an-offline-document-indexer-and-ollama-taught-me-two-things-i-did-not-expect]]
- [[2026-10-22-how-to-get-the-full-wayback-machine-history-of-any-website-no-code-or-python]]
- [[2026-12-19-how-to-estimate-web-scraping-api-costs-credit-multipliers-vs-pay-per-request-and-pay-per-gb]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-08-azure-sql-database-vs-sql-server-on-azure-vm-cost-comparison-2026]]

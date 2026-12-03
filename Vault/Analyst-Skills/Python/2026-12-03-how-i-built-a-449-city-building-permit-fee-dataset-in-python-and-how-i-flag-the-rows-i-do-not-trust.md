---
title: How I built a 449-city building permit fee dataset in Python (and how I flag
  the rows I do not trust)
date: '2026-12-03'
source: https://dev.to/rizwan884_11/how-i-built-a-449-city-building-permit-fee-dataset-in-python-and-how-i-flag-the-rows-i-do-not-4g05
domain: Python
relevance: 🔴
tags:
- '#feature'
- '#python'
related:
- '[[2026-05-03-pandas-secret-mini-language]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-04-26-filtering-rows-and-selecting-columns-the-right-way]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-05-08-prisma-relationships-finally-explained-with-mysql-side-by-side]]'
status: unread
---

> **TL;DR:** Building permit fees look like one number, but every US city calculates them differently. I put the published fee schedules of 449 cities (46 states) into one CSV and released it under CC BY 4.0. This post is about the d…

## What’s new and why it matters
Building permit fees look like one number, but every US city calculates them differently. I put the published fee schedules of 449 cities (46 states) into one CSV and released it under CC BY 4.0. This post is about the data model and the part I think matters most: not trusting every row equally. The shape of the data One row per city. The columns that carry the meaning: fee_basis : valuation (301 cities), square_feet (126) or flat (22) permit_fee_at_50000_valuation_usd : filled only where the valuation table could be reproduced exactly (91 cities) formula_reproducible : whether I could recompu…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/rizwan884_11/how-i-built-a-449-city-building-permit-fee-dataset-in-python-and-how-i-flag-the-rows-i-do-not-4g05

## Related notes
- [[2026-05-03-pandas-secret-mini-language]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-04-26-filtering-rows-and-selecting-columns-the-right-way]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-05-08-prisma-relationships-finally-explained-with-mysql-side-by-side]]

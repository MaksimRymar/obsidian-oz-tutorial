---
title: Model an AI receptionist's monthly bill in 40 lines of Python (per-minute vs
  per-caller vs per-call pricing)
date: '2026-11-29'
source: https://dev.to/dzimark/model-an-ai-receptionists-monthly-bill-in-40-lines-of-python-per-minute-vs-per-caller-vs-per-call-121n
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-26-a-15-line-python-check-for-credit-based-ai-pricing-plan-credits-top-ups-and-rollover]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]'
- '[[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]'
status: unread
---

> **TL;DR:** Every AI receptionist quote I see from a small business comes with a different unit. One vendor bills per minute of talk time, another per call , another per unique caller in a month. Put three quotes side by side and th…

## What’s new and why it matters
Every AI receptionist quote I see from a small business comes with a different unit. One vendor bills per minute of talk time, another per call , another per unique caller in a month. Put three quotes side by side and they look comparable, but they react completely differently when your calls get longer or your phone gets busier. The quickest way to see that is to model it. This post builds a tiny Python calculator that compares the three pricing models on your own call numbers, using public list prices, and then shows what happens when you change one input at a time. The three billing units P…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dzimark/model-an-ai-receptionists-monthly-bill-in-40-lines-of-python-per-minute-vs-per-caller-vs-per-call-121n

## Related notes
- [[2026-11-26-a-15-line-python-check-for-credit-based-ai-pricing-plan-credits-top-ups-and-rollover]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-08-31-subquery-vs-cte-in-sql-same-logic-one-you-can-check]]
- [[2026-11-04-let-an-ai-agent-drive-your-mac-for-a-fiftieth-of-a-cent-per-step-with-typesafe-computer-use]]

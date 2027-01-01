---
title: Did That Invoice Send Twice? Safe Retries for Workflow Automation in Python
date: '2027-01-01'
source: https://dev.to/apexcoredigital/did-that-invoice-send-twice-safe-retries-for-workflow-automation-in-python-26fj
domain: Productivity
relevance: 🟡
tags:
- '#best-practice'
- '#productivity'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-11-26-your-payment-webhook-will-arrive-twice-is-your-database-ready]]'
- '[[2026-12-31-gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-12-25-build-a-vendor-kyb-check-for-indian-companies-in-60-lines-of-python]]'
- '[[2026-12-26-turn-customer-messages-into-columns-with-three-sql-functions-on-databricks]]'
- '[[2026-12-16-how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-it-stops]]'
status: unread
---

> **TL;DR:** A workflow sends an invoice to your finance system. The network times out. Did the invoice arrive or not? If your automation retries, you may bill the customer twice. If it does not retry, you may not bill them at all. M…

## What’s new and why it matters
A workflow sends an invoice to your finance system. The network times out. Did the invoice arrive or not? If your automation retries, you may bill the customer twice. If it does not retry, you may not bill them at all. Most "the automation is broken" tickets come from this one question, and the fix is a small amount of code. This post shows a pattern with three parts: an idempotency key, a limited retry, and a place for failed jobs to wait for a person. Part 1: Give every job a key An idempotency key is a value that stays the same when the same job runs again. Build it from the business event,…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/apexcoredigital/did-that-invoice-send-twice-safe-retries-for-workflow-automation-in-python-26fj

## Related notes
- [[2026-11-26-your-payment-webhook-will-arrive-twice-is-your-database-ready]]
- [[2026-12-31-gemini-inside-sql-practical-bigquery-ai-functions-for-data-and-ops-teams]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-12-25-build-a-vendor-kyb-check-for-indian-companies-in-60-lines-of-python]]
- [[2026-12-26-turn-customer-messages-into-columns-with-three-sql-functions-on-databricks]]
- [[2026-12-16-how-to-build-a-small-job-queue-in-postgres-with-for-update-skip-locked-leases-retries-and-where-it-stops]]

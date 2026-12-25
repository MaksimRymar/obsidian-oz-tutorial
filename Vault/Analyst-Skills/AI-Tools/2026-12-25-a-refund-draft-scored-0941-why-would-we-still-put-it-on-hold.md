---
title: A refund draft scored 0.941. Why would we still put it on hold?
date: '2026-12-25'
source: https://dev.to/actigy/a-refund-draft-scored-0941-why-would-we-still-put-it-on-hold-3fdf
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]'
- '[[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]'
- '[[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]'
- '[[2026-09-12-unclassified-tests-cannot-green-an-agent-patch]]'
- '[[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]'
- '[[2026-12-24-three-gmail-signups-one-bank-finding-the-companies-hiding-in-your-free-tier]]'
status: unread
---

> **TL;DR:** Consider case HITL-00020 in Actigy BPO’s synthetic AI review queue. A support agent drafted a refund with a confidence score of 0.941. The case had no supporting evidence. A rule that sends only drafts scoring below 0.90…

## What’s new and why it matters
Consider case HITL-00020 in Actigy BPO’s synthetic AI review queue. A support agent drafted a refund with a confidence score of 0.941. The case had no supporting evidence. A rule that sends only drafts scoring below 0.90 to a reviewer would skip this one. Look at that draft alongside two other fictional refunds. All three clear the score threshold. None can proceed under the review policy we want to test. Case Score Review trigger Decision in this simulation HITL-00017 0.919 Irreversible action Escalate to the support operations lead HITL-00020 0.941 Missing evidence Hold until evidence arrive…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/actigy/a-refund-draft-scored-0941-why-would-we-still-put-it-on-hold-3fdf

## Related notes
- [[2026-10-28-give-your-ai-agent-search-demand-and-ai-answer-tools-mcp-and-function-calling-with-real-output]]
- [[2026-11-18-google-maps-rank-tracker-check-your-google-maps-ranking-from-every-street-around-you]]
- [[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]
- [[2026-09-12-unclassified-tests-cannot-green-an-agent-patch]]
- [[2026-11-23-every-misread-word-had-ocr-confidence-above-095-a-second-engine-caught-all-three]]
- [[2026-12-24-three-gmail-signups-one-bank-finding-the-companies-hiding-in-your-free-tier]]

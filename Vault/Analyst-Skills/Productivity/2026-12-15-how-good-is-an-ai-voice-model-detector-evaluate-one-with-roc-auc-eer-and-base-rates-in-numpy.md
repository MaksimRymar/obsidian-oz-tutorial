---
title: How Good Is an AI Voice Model Detector? Evaluate One With ROC AUC, EER and
  Base Rates in NumPy
date: '2026-12-15'
source: https://dev.to/taniaalwan/how-good-is-an-ai-voice-model-detector-evaluate-one-with-roc-auc-eer-and-base-rates-in-numpy-557j
domain: Productivity
relevance: 🟡
tags:
- '#feature'
- '#library'
- '#productivity'
- '#python'
- '#tool'
related:
- '[[2026-10-12-monte-carlo-bid-estimating-price-a-construction-bid-at-p80-not-a-single-number]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-09-06-exit-code-0-is-a-lie-7-ways-my-unattended-automation-silently-did-nothing]]'
- '[[2026-11-19-how-we-tested-an-ai-classifier-on-marketplace-data-two-error-rates-not-one-accuracy-number]]'
- '[[2026-12-06-is-there-a-flat-rate-ai-api-that-works-with-the-openai-sdk-four-questions-to-ask-and-a-guard-for-the-daily-limit]]'
status: unread
---

> **TL;DR:** By Tania Alwan Every AI voice model detector comes with a headline number. "99% accurate" sounds reassuring, but on its own it tells you almost nothing about what will happen when you run the detector on your own clips.…

## What’s new and why it matters
By Tania Alwan Every AI voice model detector comes with a headline number. "99% accurate" sounds reassuring, but on its own it tells you almost nothing about what will happen when you run the detector on your own clips. Accurate on which test set? At which threshold? And how often were the clips in that test set AI-generated in the first place? In an earlier post I built a toy detector. This time I go the other way: I take a detector as a black box that outputs a score per clip, and write a small Python script that evaluates it properly. It reports: ROC AUC: how well the scores rank AI clips a…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/taniaalwan/how-good-is-an-ai-voice-model-detector-evaluate-one-with-roc-auc-eer-and-base-rates-in-numpy-557j

## Related notes
- [[2026-10-12-monte-carlo-bid-estimating-price-a-construction-bid-at-p80-not-a-single-number]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-09-06-exit-code-0-is-a-lie-7-ways-my-unattended-automation-silently-did-nothing]]
- [[2026-11-19-how-we-tested-an-ai-classifier-on-marketplace-data-two-error-rates-not-one-accuracy-number]]
- [[2026-12-06-is-there-a-flat-rate-ai-api-that-works-with-the-openai-sdk-four-questions-to-ask-and-a-guard-for-the-daily-limit]]

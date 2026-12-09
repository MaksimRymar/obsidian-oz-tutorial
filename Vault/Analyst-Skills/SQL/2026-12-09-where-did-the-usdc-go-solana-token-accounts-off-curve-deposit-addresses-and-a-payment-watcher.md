---
title: Where did the USDC go? Solana token accounts, off-curve deposit addresses and
  a payment watcher
date: '2026-12-09'
source: https://dev.to/coldtill/where-did-the-usdc-go-solana-token-accounts-off-curve-deposit-addresses-and-a-payment-watcher-mkk
domain: SQL
relevance: 🟡
tags:
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-09-28-i-kept-hitting-supabase-errors-so-i-built-a-scanner-for-the-legacy-api-key-deprecation-published-false]]'
- '[[2026-10-26-building-a-reliable-python-client-for-an-async-api]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]'
status: unread
---

> **TL;DR:** If you've built crypto payments on Ethereum-style chains first, Solana has one habit that will trip you up. On an EVM chain, a USDC balance lives at the address you show the customer. On Solana it doesn't. The address yo…

## What’s new and why it matters
If you've built crypto payments on Ethereum-style chains first, Solana has one habit that will trip you up. On an EVM chain, a USDC balance lives at the address you show the customer. On Solana it doesn't. The address you show is the owner , and the USDC sits in a separate token account that the owner controls. One owner can have one token account for a mint, or several, or none yet. Most of the time a wallet hides this completely. It bites when you write code: a payment watcher, a test script that pays your own checkout, a support tool for the "I sent it, where is it?" ticket. This post walks…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/coldtill/where-did-the-usdc-go-solana-token-accounts-off-curve-deposit-addresses-and-a-payment-watcher-mkk

## Related notes
- [[2026-10-29-isolation-levels-how-the-last-item-in-stock-gets-sold-twice]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-09-28-i-kept-hitting-supabase-errors-so-i-built-a-scanner-for-the-legacy-api-key-deprecation-published-false]]
- [[2026-10-26-building-a-reliable-python-client-for-an-async-api]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-10-27-find-low-stock-products-in-a-shopify-csv-with-60-lines-of-python]]

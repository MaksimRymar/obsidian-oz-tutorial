---
title: 'Customer-facing AI agents that hold up in production: 8 patterns'
date: '2026-12-29'
source: https://dev.to/dave_pavlov/customer-facing-ai-agents-that-hold-up-in-production-8-patterns-4p1a
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-09-07-like-in-sql-explained-for-beginners]]'
- '[[2026-12-28-green-tests-lied-to-me-testing-the-boundary-where-the-model-answers]]'
- '[[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]'
- '[[2026-12-28-approval-classes-for-service-desk-agents-from-read-only-to-policy-exception]]'
- '[[2026-08-31-let-your-saas-customers-ask-their-data-questions-without-handing-over-the-keys]]'
status: unread
---

> **TL;DR:** A tenant texts at 9:40 PM: "water on the kitchen floor again". A useful agent has to work out that this is a repair, ask where the water comes from, get a photo, check for danger, remember last month's leak, and hand a c…

## What’s new and why it matters
A tenant texts at 9:40 PM: "water on the kitchen floor again". A useful agent has to work out that this is a repair, ask where the water comes from, get a photo, check for danger, remember last month's leak, and hand a complete case to a person. It also has to answer within seconds, every time. I own the architecture of Restlord , property management software where four agents do this kind of work: Emma talks to tenants, Sam to landlords, Kate keeps the books and Mike handles repairs. The domain is rentals, but the design fits any product where an agent talks to customers and prepares work for…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/dave_pavlov/customer-facing-ai-agents-that-hold-up-in-production-8-patterns-4p1a

## Related notes
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-09-07-like-in-sql-explained-for-beginners]]
- [[2026-12-28-green-tests-lied-to-me-testing-the-boundary-where-the-model-answers]]
- [[2026-11-13-5-sql-mistakes-that-return-the-wrong-number-with-no-error-reproduce-each-one-in-postgres]]
- [[2026-12-28-approval-classes-for-service-desk-agents-from-read-only-to-policy-exception]]
- [[2026-08-31-let-your-saas-customers-ask-their-data-questions-without-handing-over-the-keys]]

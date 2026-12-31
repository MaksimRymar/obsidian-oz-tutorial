---
title: A two-tenant replay script for catching IDOR and broken function auth in your
  API
date: '2026-12-31'
source: https://dev.to/lena_esther_52c8ebd0491cf/a-two-tenant-replay-script-for-catching-idor-and-broken-function-auth-in-your-api-2pjm
domain: Productivity
relevance: 🟡
tags:
- '#productivity'
- '#python'
- '#tool'
- '#tutorial'
related:
- '[[2026-09-21-i-ran-a-contract-check-against-the-swagger-petstore-here-is-what-came-back]]'
- '[[2026-12-25-testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider]]'
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-05-08-prisma-relationships-finally-explained-with-mysql-side-by-side]]'
- '[[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]'
- '[[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]'
status: unread
---

> **TL;DR:** Most broken access control bugs in APIs are not clever. User A asks for object 42, object 42 belongs to User B, and the server hands it over. A scanner that never logs in cannot see this, because it has no idea who User…

## What’s new and why it matters
Most broken access control bugs in APIs are not clever. User A asks for object 42, object 42 belongs to User B, and the server hands it over. A scanner that never logs in cannot see this, because it has no idea who User A or User B is. The fix on the testing side is boring and effective: give your test two identities per role, in two tenants, and replay every request from one identity with the other identity's session. Below is a small kit you can drop into a repo to do exactly that against a staging API. 1. Describe identities, not just credentials Put this in identities.yaml . The point is t…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/lena_esther_52c8ebd0491cf/a-two-tenant-replay-script-for-catching-idor-and-broken-function-auth-in-your-api-2pjm

## Related notes
- [[2026-09-21-i-ran-a-contract-check-against-the-swagger-petstore-here-is-what-came-back]]
- [[2026-12-25-testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider]]
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-05-08-prisma-relationships-finally-explained-with-mysql-side-by-side]]
- [[2026-11-05-your-ai-says-fixed-would-a-test-notice-if-it-wasnt]]
- [[2026-11-16-run-prompt-injection-tests-in-ci-with-pytest-and-github-actions]]

---
title: Two successful replies, one API call. Testing retries in an MCP tool
date: '2027-01-01'
source: https://dev.to/anshin000/two-successful-replies-one-api-call-testing-retries-in-an-mcp-tool-116m
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-25-testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider]]'
- '[[2026-12-31-why-a-missing-salary-field-can-hide-two-pay-ranges-in-the-greenhouse-job-board-api]]'
- '[[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]'
- '[[2026-08-06-building-an-mcp-tool-call-test-rig-with-the-python-sdk-in-2026]]'
status: unread
---

> **TL;DR:** An agent gets permission to call a model once. The provider answers, the connector saves the result, and then the connection drops. The caller never sees the reply. What should happen on retry? In our test the caller can…

## What’s new and why it matters
An agent gets permission to call a model once. The provider answers, the connector saves the result, and then the connection drops. The caller never sees the reply. What should happen on retry? In our test the caller can get a successful reply twice. The provider still sees exactly one call. The interesting part is that the same count can also hide a missing quota check . The retry that tells you nothing about quota At our venture studio, founders need access to services we pay for. We wanted to give a project a small allowance without passing the provider key around. I work on GateByKey, and…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/anshin000/two-successful-replies-one-api-call-testing-retries-in-an-mcp-tool-116m

## Related notes
- [[2026-12-25-testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider]]
- [[2026-12-31-why-a-missing-salary-field-can-hide-two-pay-ranges-in-the-greenhouse-job-board-api]]
- [[2026-10-30-count-accepted-jobs-not-successful-api-calls-when-comparing-ai-workflows]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]
- [[2026-08-06-building-an-mcp-tool-call-test-rig-with-the-python-sdk-in-2026]]

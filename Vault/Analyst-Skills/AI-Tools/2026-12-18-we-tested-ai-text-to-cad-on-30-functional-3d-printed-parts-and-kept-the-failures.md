---
title: We Tested AI Text-to-CAD on 30 Functional 3D-Printed Parts (and Kept the Failures)
date: '2026-12-18'
source: https://dev.to/hamer2014/we-tested-ai-text-to-cad-on-30-functional-3d-printed-parts-and-kept-the-failures-3fdb
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-08-20-build-a-50-line-harness-to-test-whether-a-free-model-endpoint-can-fix-broken-json]]'
- '[[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]'
- '[[2026-07-18-im-not-a-real-developer-so-i-built-my-app-the-simplest-way-possible]]'
- '[[2026-10-25-a-free-python-script-to-audit-your-sites-on-page-seo-titles-meta-h1s-broken-links]]'
- '[[2026-11-26-comparing-leading-ai-frameworks-for-enterprise-performance]]'
- '[[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]'
status: unread
---

> **TL;DR:** Most AI 3D generators output polygon meshes. That works for figurines, but if you are 3D printing a functional bracket, cable clip, or electronics enclosure, a triangle mesh breaks down the moment a 4.2 mm screw hole nee…

## What’s new and why it matters
Most AI 3D generators output polygon meshes. That works for figurines, but if you are 3D printing a functional bracket, cable clip, or electronics enclosure, a triangle mesh breaks down the moment a 4.2 mm screw hole needs to become 4.5 mm. While building CadForPrint (which runs build123d / OpenCascade inside a sandboxed Python renderer), we wanted to measure how reliably an LLM generates editable parametric STEP solids —not just whether a script renders once, but whether changing a single millimeter parameter afterward still yields the right geometry. Test protocol 30 new English prompts for…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/hamer2014/we-tested-ai-text-to-cad-on-30-functional-3d-printed-parts-and-kept-the-failures-3fdb

## Related notes
- [[2026-08-20-build-a-50-line-harness-to-test-whether-a-free-model-endpoint-can-fix-broken-json]]
- [[2026-12-17-how-much-does-a-coding-agent-pay-to-reread-the-same-build-log]]
- [[2026-07-18-im-not-a-real-developer-so-i-built-my-app-the-simplest-way-possible]]
- [[2026-10-25-a-free-python-script-to-audit-your-sites-on-page-seo-titles-meta-h1s-broken-links]]
- [[2026-11-26-comparing-leading-ai-frameworks-for-enterprise-performance]]
- [[2026-11-18-how-to-find-out-what-1000-websites-are-built-with-and-what-you-cant-see-from-outside]]

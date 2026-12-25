---
title: Building a Zero-Dependency CycloneDX 1.6 TLS CBOM and SVG Readiness Badge API
  in Python Without SSRF Holes
date: '2026-12-25'
source: https://dev.to/nyxsynth/building-a-zero-dependency-cyclonedx-16-tls-cbom-and-svg-readiness-badge-api-in-python-without-294m
domain: SQL
relevance: 🔴
tags:
- '#library'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-25-testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider]]'
- '[[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-10-15-see-every-google-ad-a-competitor-runs-from-just-their-domain-curl-python-n8n]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
status: unread
---

> **TL;DR:** When you ship a public web tool that accepts a user-supplied domain name and probes port 443 over TLS, the easiest bug to ship is an SSRF hole. The second easiest bug is returning an ad-hoc JSON blob that no compliance p…

## What’s new and why it matters
When you ship a public web tool that accepts a user-supplied domain name and probes port 443 over TLS, the easiest bug to ship is an SSRF hole. The second easiest bug is returning an ad-hoc JSON blob that no compliance pipeline or CI check can actually consume. While building NyxGuard , we wanted engineers to be able to inspect any public host for TLS 1.3 cipher posture, X.509 leaf certificate metadata, and transport security headers, then pull either a standard CycloneDX 1.6 Cryptographic Bill of Materials (CBOM) JSON file or an embeddable SVG readiness badge directly from CI or a README. We…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/nyxsynth/building-a-zero-dependency-cyclonedx-16-tls-cbom-and-svg-readiness-badge-api-in-python-without-294m

## Related notes
- [[2026-12-25-testing-prompts-in-ci-without-api-keys-regression-tests-with-a-mock-provider]]
- [[2026-11-11-five-security-tests-for-mcp-servers-and-agents-in-173-lines-of-python]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-10-15-see-every-google-ad-a-competitor-runs-from-just-their-domain-curl-python-n8n]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]

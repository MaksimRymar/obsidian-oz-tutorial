---
title: Santa's route through eleven DigitalOcean regions
date: '2026-12-24'
source: https://dev.to/remdore/santas-route-through-eleven-digitalocean-regions-1bj8
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]'
- '[[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]'
- '[[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]'
- '[[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]'
- '[[2026-09-24-my-alert-fired-7-times-across-1963-pairs-i-assumed-the-thresholds-were-too-high-they-were-and-it-didnt-matter]]'
status: unread
---

> **TL;DR:** Santa has one night to visit every house, and the order he visits them in matters more than his speed. I wanted to see how much the order matters on a real network, so I gave him eleven houses: one small Droplet in each…

## What’s new and why it matters
Santa has one night to visit every house, and the order he visits them in matters more than his speed. I wanted to see how much the order matters on a real network, so I gave him eleven houses: one small Droplet in each of eleven DigitalOcean regions. He starts and ends in Toronto (tor1), the region closest to the North Pole, and has to pass a present through every other region on the way. The code, the raw results and the charts are in DimitrovK/santa-route . The setup Each Droplet was the smallest size, 1 vCPU and 1 GB, running Ubuntu 24.04 with default kernel settings. They were up for unde…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/remdore/santas-route-through-eleven-digitalocean-regions-1bj8

## Related notes
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-11-17-my-checks-would-have-said-all-passed-two-of-them-were-never-counted]]
- [[2026-10-08-my-ai-agent-script-almost-burned-through-a-25-budget-in-one-afternoon-heres-the-10-line-python-fix]]
- [[2026-10-26-48-hour-field-notes-my-free-box-looked-slow-until-i-logged-the-gap-between-requests]]
- [[2026-11-08-48-hour-field-notes-my-slow-free-endpoint-was-three-different-clocks-in-one-request]]
- [[2026-09-24-my-alert-fired-7-times-across-1963-pairs-i-assumed-the-thresholds-were-too-high-they-were-and-it-didnt-matter]]

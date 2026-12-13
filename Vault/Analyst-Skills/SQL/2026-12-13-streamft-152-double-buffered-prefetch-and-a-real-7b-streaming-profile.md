---
title: 'Streamft 1.5.2: double-buffered prefetch and a real 7B streaming profile'
date: '2026-12-13'
source: https://dev.to/mycute_97b39c4e34027570f9/streamft-152-double-buffered-prefetch-and-a-real-7b-streaming-profile-50nn
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#library'
- '#sql'
- '#tool'
related:
- '[[2026-10-16-i-read-a-cuda-inference-engines-symbols-with-ghidra-then-made-it-12-faster-on-my-3090]]'
- '[[2026-07-23-btree-height-after-delete-postgresql-fast-root]]'
- '[[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]'
- '[[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]'
- '[[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]'
- '[[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]'
status: unread
---

> **TL;DR:** The Streamft 1.5.1 baseline trained a 0.5B NF4 model at 0.615 s/step on a 6 GB laptop GPU. The catch: the whole model fit in VRAM, so that run never touched the disk-streaming path. This release measures the path that ac…

## What’s new and why it matters
The Streamft 1.5.1 baseline trained a 0.5B NF4 model at 0.615 s/step on a 6 GB laptop GPU. The catch: the whole model fit in VRAM, so that run never touched the disk-streaming path. This release measures the path that actually streams. I ran Qwen2.5-7B NF4 (28 decoder blocks, about 4 GB on disk) on an RTX 3050 Laptop with 6 GB, sequence 64, LoRA r=8 on attention, bf16 head, as-stored shared weights and a CPU activation cache. The 7B base plus its head does not fit, so every block is loaded from the mmap store on demand. The numbers configuration step median peak VRAM 1 block, no prefetch 2.787…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/mycute_97b39c4e34027570f9/streamft-152-double-buffered-prefetch-and-a-real-7b-streaming-profile-50nn

## Related notes
- [[2026-10-16-i-read-a-cuda-inference-engines-symbols-with-ghidra-then-made-it-12-faster-on-my-3090]]
- [[2026-07-23-btree-height-after-delete-postgresql-fast-root]]
- [[2026-09-22-we-have-no-marketing-state-table-only-five-sql-windows-over-timestamps-we-already-had]]
- [[2026-09-05-a-frozen-test-is-not-coverage-a-merge-gate-for-agent-patches]]
- [[2026-09-01-i-raced-six-models-against-each-other-on-digitalocean-inference-the-cheapest-one-won]]
- [[2026-11-29-scanned-pdfs-to-text-in-chinese-japanese-and-50-other-languages-without-sending-files-to-an-ocr-api]]

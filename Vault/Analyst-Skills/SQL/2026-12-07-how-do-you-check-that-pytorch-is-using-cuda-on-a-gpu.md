---
title: How do you check that PyTorch is using CUDA on a GPU?
date: '2026-12-07'
source: https://dev.to/viswaretas_kotra/how-do-you-check-that-pytorch-is-using-cuda-on-a-gpu-58j5
domain: SQL
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]'
- '[[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]'
- '[[2026-10-31-opendsec-self-hosted-sandboxes-for-rl-rollouts-and-code-running-agents]]'
- '[[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]'
- '[[2026-10-27-calibrating-intel-quick-sync-hevc-a-cliff-at-28-and-a-preset-that-does-nothing]]'
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
status: unread
---

> **TL;DR:** Call torch.cuda.is_available() , print torch.version.cuda and a tensor's .device , and look for your Python process in nvidia-smi . On Nodus, the same check runs as a Job on an NVIDIA L4 with the nodus/pytorch image, whi…

## What’s new and why it matters
Call torch.cuda.is_available() , print torch.version.cuda and a tensor's .device , and look for your Python process in nvidia-smi . On Nodus, the same check runs as a Job on an NVIDIA L4 with the nodus/pytorch image, which ships a CUDA build of PyTorch. You don't "enable" CUDA in PyTorch: if is_available() is False and torch.version.cuda is None , you installed a CPU-only wheel, and no driver update will fix that. This post covers whether PyTorch is on the GPU at all. If it is, but slow or out of memory, go to low GPU utilization in PyTorch or the CUDA out of memory checklist . What is the fas…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/viswaretas_kotra/how-do-you-check-that-pytorch-is-using-cuda-on-a-gpu-58j5

## Related notes
- [[2026-11-18-two-hallucination-tests-you-can-run-before-you-pay-for-a-judge-model]]
- [[2026-11-23-reading-pdfs-with-no-extractable-text-from-a-glyph-table-ai-drafts-it-once-then-every-run-is-free-and-identical]]
- [[2026-10-31-opendsec-self-hosted-sandboxes-for-rl-rollouts-and-code-running-agents]]
- [[2026-11-24-how-to-get-jobs-from-the-greenhouse-job-board-api]]
- [[2026-10-27-calibrating-intel-quick-sync-hevc-a-cliff-at-28-and-a-preset-that-does-nothing]]
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]

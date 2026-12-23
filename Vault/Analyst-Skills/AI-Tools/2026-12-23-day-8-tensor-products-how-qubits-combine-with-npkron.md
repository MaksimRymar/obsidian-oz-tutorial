---
title: 'Day 8: Tensor Products (How Qubits Combine with np.kron)'
date: '2026-12-23'
source: https://dev.to/thequantumobserver/day-8-tensor-products-how-qubits-combine-with-npkron-46fm
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-03-13-you-dont-need-a-framework-building-reliable-ai-agents-from-first-principles]]'
- '[[2026-10-17-i-added-a-fourth-shard-in-python-and-75-of-the-keys-moved]]'
- '[[2026-03-24-two-hospitals-matched-patient-records-without-sharing-a-single-name]]'
- '[[2026-12-16-how-to-find-youtube-outlier-videos-with-python-no-api-key-no-quota]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-08-11-stop-doing-it-manually-7-ai-automation-workflows-worth-building-this-weekend]]'
status: unread
---

> **TL;DR:** Welcome to Day 8 of 100 Days of Quantum Computing ! For seven days we've worked with one qubit at a time. Real quantum computers use many qubits together, so today we learn how to combine them. The tool is the tensor pro…

## What’s new and why it matters
Welcome to Day 8 of 100 Days of Quantum Computing ! For seven days we've worked with one qubit at a time. Real quantum computers use many qubits together, so today we learn how to combine them. The tool is the tensor product , written ⊗, and in NumPy it's a single function: np.kron . Two qubits, four amplitudes One qubit has two amplitudes, for |0⟩ and |1⟩. Two qubits have four, one for each pair of outcomes: |00⟩, |01⟩, |10⟩ and |11⟩. The tensor product builds that 4-amplitude vector from two 2-amplitude vectors: import numpy as np ket0 = np . array ( [ 1 , 0 ] ) ket1 = np . array ( [ 0 , 1 ]…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/thequantumobserver/day-8-tensor-products-how-qubits-combine-with-npkron-46fm

## Related notes
- [[2026-03-13-you-dont-need-a-framework-building-reliable-ai-agents-from-first-principles]]
- [[2026-10-17-i-added-a-fourth-shard-in-python-and-75-of-the-keys-moved]]
- [[2026-03-24-two-hospitals-matched-patient-records-without-sharing-a-single-name]]
- [[2026-12-16-how-to-find-youtube-outlier-videos-with-python-no-api-key-no-quota]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-08-11-stop-doing-it-manually-7-ai-automation-workflows-worth-building-this-weekend]]

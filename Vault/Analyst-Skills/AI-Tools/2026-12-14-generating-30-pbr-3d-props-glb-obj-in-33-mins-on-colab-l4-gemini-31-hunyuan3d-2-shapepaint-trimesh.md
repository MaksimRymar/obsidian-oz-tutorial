---
title: 'Generating 30 PBR 3D Props (.GLB + .OBJ) in 33 Mins on Colab L4: Gemini 3.1
  + Hunyuan3D-2 Shape/Paint & Trimesh'
date: '2026-12-14'
source: https://dev.to/woojinlim530/generating-30-pbr-3d-props-glb-obj-in-33-mins-on-colab-l4-gemini-31-hunyuan3d-2-33hb
domain: AI-Tools
relevance: 🔴
tags:
- '#ai'
- '#feature'
- '#python'
- '#support-analytics'
- '#tool'
- '#zendesk'
related:
- '[[2026-09-25-why-regex-sql-converters-break-on-legacy-stored-procedures-and-how-to-fix-them]]'
- '[[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]'
- '[[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]'
- '[[2026-04-11-master-mysql-views-and-window-functions-advanced-query-optimization-guide]]'
- '[[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]'
- '[[2026-03-30-build-a-productionready-sql-evaluation-engine-for-llms]]'
status: unread
---

> **TL;DR:** Generating a cohesive, game-ready 3D prop pack from scratch usually means either paying hundreds for custom modeling or spending weeks wrangling inconsistent meshes, floating pivot origins, and broken UV textures. In thi…

## What’s new and why it matters
Generating a cohesive, game-ready 3D prop pack from scratch usually means either paying hundreds for custom modeling or spending weeks wrangling inconsistent meshes, floating pivot origins, and broken UV textures. In this breakdown, I will walk through the exact automated pipeline we ran on a single Google Colab L4 (24 GB VRAM) to generate 30 stylized cyberpunk PBR 3D props ( .GLB + .OBJ / .MTL / .PNG ) in ~32.8 minutes (~ 2.05 Colab L4 compute units total), including the two real Hunyuan3D-2 dependency/API breakages we hit on Colab and how we fixed them. 1. Phase 1 — Studio 3/4-View Concept G…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/woojinlim530/generating-30-pbr-3d-props-glb-obj-in-33-mins-on-colab-l4-gemini-31-hunyuan3d-2-33hb

## Related notes
- [[2026-09-25-why-regex-sql-converters-break-on-legacy-stored-procedures-and-how-to-fix-them]]
- [[2026-09-01-seeding-fixtures-realistic-test-data-for-warehouse-integration-tests]]
- [[2026-11-18-9-postgresql-fixes-that-took-real-queries-from-100-ms-to-under-1-ms-with-explain-output]]
- [[2026-04-11-master-mysql-views-and-window-functions-advanced-query-optimization-guide]]
- [[2026-09-03-speeding-up-a-slow-plsql-routine-with-bulk-collect-and-forall]]
- [[2026-03-30-build-a-productionready-sql-evaluation-engine-for-llms]]

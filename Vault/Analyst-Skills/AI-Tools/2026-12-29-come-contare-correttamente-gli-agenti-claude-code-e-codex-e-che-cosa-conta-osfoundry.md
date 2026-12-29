---
title: Come contare correttamente gli agenti Claude Code e Codex, e che cosa conta
  osFoundry
date: '2026-12-29'
source: https://dev.to/bbt-it/come-contare-correttamente-gli-agenti-claude-code-e-codex-e-che-cosa-conta-osfoundry-19da
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
related:
- '[[2026-12-27-perch-il-giapponese-consuma-pi-token-dellinglese-se-non-dipende-solo-da-utf-8]]'
- '[[2026-12-24-perch-un-secondo-server-di-sviluppo-parte-sulla-porta-3000-senza-errore-eaddrinuse]]'
- '[[2026-12-28-che-cosa-legge-davvero-claude-quando-gli-dai-una-lavagna-di-osfoundry]]'
- '[[2026-12-28-dalle-900-alle-1300-sono-quattro-ore-allora-perch-arrotondando-a-15-minuti-viene-345]]'
- '[[2026-10-11-localllm-agent-toolkit-guida-architetturale-per-distribuire-agenti-ai-autonomi-in-produzione-a-costo-api-zero]]'
- '[[2026-10-11-how-to-build-a-production-ready-local-ai-agent-with-zero-api-costs-fastapi-chromadb-e-llamaindex]]'
status: unread
---

> **TL;DR:** 1.719 sessioni o 118? Entrambe le cifre descrivono gli stessi 26 giorni di uso di Claude Code da parte di una persona. Una issue GitHub del 2026-02-05 riferisce che il report /insights dava la prima e stats-cache.json la…

## What’s new and why it matters
1.719 sessioni o 118? Entrambe le cifre descrivono gli stessi 26 giorni di uso di Claude Code da parte di una persona. Una issue GitHub del 2026-02-05 riferisce che il report /insights dava la prima e stats-cache.json la seconda, un fattore di circa 14,5, e che il divario coincideva con un uso intenso dei subagenti (1.565 chiamate TaskCreate). La richiesta era di stampare entrambe: "118 sessions spawning 1,601 agent tasks". Questo è il problema delle metriche di una dashboard di agenti in un esempio. "Quanti agenti" ha più risposte oneste, e ogni modo di contare risponde a una domanda diversa.…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/bbt-it/come-contare-correttamente-gli-agenti-claude-code-e-codex-e-che-cosa-conta-osfoundry-19da

## Related notes
- [[2026-12-27-perch-il-giapponese-consuma-pi-token-dellinglese-se-non-dipende-solo-da-utf-8]]
- [[2026-12-24-perch-un-secondo-server-di-sviluppo-parte-sulla-porta-3000-senza-errore-eaddrinuse]]
- [[2026-12-28-che-cosa-legge-davvero-claude-quando-gli-dai-una-lavagna-di-osfoundry]]
- [[2026-12-28-dalle-900-alle-1300-sono-quattro-ore-allora-perch-arrotondando-a-15-minuti-viene-345]]
- [[2026-10-11-localllm-agent-toolkit-guida-architetturale-per-distribuire-agenti-ai-autonomi-in-produzione-a-costo-api-zero]]
- [[2026-10-11-how-to-build-a-production-ready-local-ai-agent-with-zero-api-costs-fastapi-chromadb-e-llamaindex]]

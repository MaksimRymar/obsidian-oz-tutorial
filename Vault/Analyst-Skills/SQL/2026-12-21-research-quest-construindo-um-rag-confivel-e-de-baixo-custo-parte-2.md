---
title: 'Research Quest: construindo um RAG confiável e de baixo custo — Parte 2'
date: '2026-12-21'
source: https://dev.to/wilzinh/research-quest-construindo-um-rag-confiavel-e-de-baixo-custo-parte-2-3lli
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#sql'
related:
- '[[2026-11-17-research-quest-construindo-um-rag-confivel-e-de-baixo-custo-parte-1]]'
- '[[2026-08-12-thread-safety-em-net-10-e-python-gil-e-race-conditions]]'
- '[[2026-03-23-avaliador-sinttico-como-funciona-no-pitugus]]'
- '[[2026-10-24-testando-um-agente-de-ia-antes-de-deixar-ele-escrever-no-crm-com-pytest]]'
- '[[2026-02-20-python-opensearch-e-bi-construindo-dashboards-em-tempo-real]]'
- '[[2026-03-05-a-pegadinha-do-auto-incremento-como-o-serial-do-postgresql-se-compara-a-outros-sgbds]]'
status: unread
---

> **TL;DR:** Na primeira parte, apresentei o problema do Research Quest e as decisões que orientaram a arquitetura do MVP. Agora vamos acompanhar o primeiro fluxo técnico da aplicação: o caminho percorrido por um arquivo Markdown ou…

## What’s new and why it matters
Na primeira parte, apresentei o problema do Research Quest e as decisões que orientaram a arquitetura do MVP. Agora vamos acompanhar o primeiro fluxo técnico da aplicação: o caminho percorrido por um arquivo Markdown ou TXT entre o upload e a persistência no PostgreSQL com pgvector. O objetivo dessa etapa é simples: transformar texto bruto em unidades menores, identificáveis e comparáveis semanticamente. upload → validação → deduplicação → chunks → embeddings → pgvector Começando pelo contrato de entrada O endpoint de documentos recebe um arquivo como multipart/form-data . A API não confia ape…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/wilzinh/research-quest-construindo-um-rag-confiavel-e-de-baixo-custo-parte-2-3lli

## Related notes
- [[2026-11-17-research-quest-construindo-um-rag-confivel-e-de-baixo-custo-parte-1]]
- [[2026-08-12-thread-safety-em-net-10-e-python-gil-e-race-conditions]]
- [[2026-03-23-avaliador-sinttico-como-funciona-no-pitugus]]
- [[2026-10-24-testando-um-agente-de-ia-antes-de-deixar-ele-escrever-no-crm-com-pytest]]
- [[2026-02-20-python-opensearch-e-bi-construindo-dashboards-em-tempo-real]]
- [[2026-03-05-a-pegadinha-do-auto-incremento-como-o-serial-do-postgresql-se-compara-a-outros-sgbds]]

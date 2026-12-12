---
title: Hice un chatbot que convierte español en SQL y aprendí a no confiar ciegamente
  en el LLM
date: '2026-12-12'
source: https://dev.to/kevin_hinojosa/hice-un-chatbot-que-convierte-espanol-en-sql-y-aprendi-a-no-confiar-ciegamente-en-el-llm-335j
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#sql'
- '#tool'
related:
- '[[2026-10-02-por-qu-usar-on-delete-cascade-en-sql-te-puede-costar-caro-arquitectura-de-bd-real]]'
- '[[2026-10-04-de-git-push-a-produccin-sin-sorpresas-sast-con-bandit-en-un-pipeline-de-github-actions]]'
- '[[2026-05-11-cmo-constru-un-morning-briefing-con-ia-que-se-ejecuta-solo-cada-maana]]'
- '[[2026-07-22-tablas-html-con-datos-ocultos-cmo-extraer-lo-que-no-se-ve]]'
- '[[2026-07-05-agentes-que-se-auto-corrigen-text-to-sql-con-smolagents-hugging-face]]'
- '[[2026-10-09-fastapi-contratos-para-correos-temporales-en-ci]]'
status: unread
---

> **TL;DR:** Para el curso de Base de Datos II nos pidieron algo que suena simple: una web donde escribes en español algo como "muéstrame los 5 productos más caros" y la app lo convierte en SQL, lo ejecuta y te devuelve una tabla. Lo…

## What’s new and why it matters
Para el curso de Base de Datos II nos pidieron algo que suena simple: una web donde escribes en español algo como "muéstrame los 5 productos más caros" y la app lo convierte en SQL, lo ejecuta y te devuelve una tabla. Lo difícil no es que el modelo escriba SQL. Lo difícil es decidir qué pasa cuando se equivoca , o cuando alguien le pide DROP TABLE . Soy Kevin, estudiante de Ingeniería de Sistemas en la Universidad Privada de Tacna. En este artículo cuento la parte de la aplicación: cómo se pasa del español al SQL, cómo le doy el esquema al modelo y, sobre todo, las capas de seguridad que puse…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/kevin_hinojosa/hice-un-chatbot-que-convierte-espanol-en-sql-y-aprendi-a-no-confiar-ciegamente-en-el-llm-335j

## Related notes
- [[2026-10-02-por-qu-usar-on-delete-cascade-en-sql-te-puede-costar-caro-arquitectura-de-bd-real]]
- [[2026-10-04-de-git-push-a-produccin-sin-sorpresas-sast-con-bandit-en-un-pipeline-de-github-actions]]
- [[2026-05-11-cmo-constru-un-morning-briefing-con-ia-que-se-ejecuta-solo-cada-maana]]
- [[2026-07-22-tablas-html-con-datos-ocultos-cmo-extraer-lo-que-no-se-ve]]
- [[2026-07-05-agentes-que-se-auto-corrigen-text-to-sql-con-smolagents-hugging-face]]
- [[2026-10-09-fastapi-contratos-para-correos-temporales-en-ci]]

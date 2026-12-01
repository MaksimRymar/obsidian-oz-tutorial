---
title: Falha no Cacti é explorada após publicação de PoC
date: '2026-12-01'
source: https://dev.to/guiadeti/falha-no-cacti-e-explorada-apos-publicacao-de-poc-hhk
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-30-falha-no-digit-permite-injeo-sql-sem-autenticao-em-sistemas-governamentais]]'
- '[[2026-07-22-sql-melhores-prticas-de-segurana]]'
- '[[2026-11-21-wordpress-715-corrige-19-avisos-de-segurana-cinco-de-alta-gravidade]]'
- '[[2026-11-17-curso-gratuito-de-python-bsico-aulas-prticas-e-certificado]]'
- '[[2026-04-13-reduzindo-o-ttft-em-streaming-de-ia-padres-de-arquitetura-para-flush-por-yield-no-django]]'
- '[[2026-11-17-research-quest-construindo-um-rag-confivel-e-de-baixo-custo-parte-1]]'
status: unread
---

> **TL;DR:** PoC transforma falha em execução de comandos Atacantes começaram a explorar uma vulnerabilidade de alta gravidade no Cacti um dia depois da publicação de uma prova de conceito (PoC). O Cacti é uma ferramenta de código ab…

## What’s new and why it matters
PoC transforma falha em execução de comandos Atacantes começaram a explorar uma vulnerabilidade de alta gravidade no Cacti um dia depois da publicação de uma prova de conceito (PoC). O Cacti é uma ferramenta de código aberto para monitorar redes e gerar gráficos com dados de dispositivos como roteadores, servidores e switches. A falha de injeção de SQL afeta o Cacti Core 1.2.31. Um usuário autenticado com permissões padrão de Normal User pode obter acesso de leitura e gravação ao banco de dados da aplicação, alcançar privilégios administrativos e, por meio de recursos administrativos, executar…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/guiadeti/falha-no-cacti-e-explorada-apos-publicacao-de-poc-hhk

## Related notes
- [[2026-11-30-falha-no-digit-permite-injeo-sql-sem-autenticao-em-sistemas-governamentais]]
- [[2026-07-22-sql-melhores-prticas-de-segurana]]
- [[2026-11-21-wordpress-715-corrige-19-avisos-de-segurana-cinco-de-alta-gravidade]]
- [[2026-11-17-curso-gratuito-de-python-bsico-aulas-prticas-e-certificado]]
- [[2026-04-13-reduzindo-o-ttft-em-streaming-de-ia-padres-de-arquitetura-para-flush-por-yield-no-django]]
- [[2026-11-17-research-quest-construindo-um-rag-confivel-e-de-baixo-custo-parte-1]]

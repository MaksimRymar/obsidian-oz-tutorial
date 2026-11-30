---
title: Falha no DIGIT permite injeção SQL sem autenticação em sistemas governamentais
date: '2026-11-30'
source: https://dev.to/guiadeti/falha-no-digit-permite-injecao-sql-sem-autenticacao-em-sistemas-governamentais-145i
domain: SQL
relevance: 🟡
tags:
- '#sql'
related:
- '[[2026-11-21-debian-138-rene-correes-no-grub-glibc-e-servios-de-servidor]]'
- '[[2026-11-21-wordpress-715-corrige-19-avisos-de-segurana-cinco-de-alta-gravidade]]'
- '[[2026-11-17-curso-gratuito-de-python-bsico-aulas-prticas-e-certificado]]'
- '[[2026-07-22-sql-melhores-prticas-de-segurana]]'
- '[[2026-04-21-constru-uma-biblioteca-python-que-unifica-apis-de-mercado-financeiro-brasileiro]]'
- '[[2026-11-24-whmcs-corrige-trs-falhas-incluindo-injeo-de-sql-e-execuo-remota-de-cdigo]]'
status: unread
---

> **TL;DR:** Falha atinge serviço de acesso do DIGIT A vulnerabilidade CVE-2026-136706 permite executar comandos SQL sem credenciais em instalações do DIGIT Core v2.9. O problema está no User and Access Control Service, módulo de con…

## What’s new and why it matters
Falha atinge serviço de acesso do DIGIT A vulnerabilidade CVE-2026-136706 permite executar comandos SQL sem credenciais em instalações do DIGIT Core v2.9. O problema está no User and Access Control Service, módulo de controle de usuários e acessos da plataforma aberta desenvolvida pela eGov Foundation e usada por administrações públicas. Identificada pelo pesquisador Sarthak Chauhan e divulgada em 25 de novembro de 2026, a falha é classificada como CWE-89, ou injeção de SQL. Quando o sistema não filtra adequadamente caracteres especiais em entradas, um invasor pode manipular uma requisição env…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/guiadeti/falha-no-digit-permite-injecao-sql-sem-autenticacao-em-sistemas-governamentais-145i

## Related notes
- [[2026-11-21-debian-138-rene-correes-no-grub-glibc-e-servios-de-servidor]]
- [[2026-11-21-wordpress-715-corrige-19-avisos-de-segurana-cinco-de-alta-gravidade]]
- [[2026-11-17-curso-gratuito-de-python-bsico-aulas-prticas-e-certificado]]
- [[2026-07-22-sql-melhores-prticas-de-segurana]]
- [[2026-04-21-constru-uma-biblioteca-python-que-unifica-apis-de-mercado-financeiro-brasileiro]]
- [[2026-11-24-whmcs-corrige-trs-falhas-incluindo-injeo-de-sql-e-execuo-remota-de-cdigo]]

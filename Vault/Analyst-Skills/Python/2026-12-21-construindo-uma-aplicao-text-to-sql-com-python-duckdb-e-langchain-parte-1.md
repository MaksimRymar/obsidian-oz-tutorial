---
title: Construindo uma aplicação Text-to-SQL com Python, DuckDB e LangChain (Parte
  1)
date: '2026-12-21'
source: https://dev.to/yurisales/construindo-uma-aplicacao-text-to-sql-com-python-duckdb-e-langchain-parte-1-hjb
domain: Python
relevance: 🟡
tags:
- '#ai'
- '#library'
- '#python'
- '#sql'
- '#tool'
- '#zendesk'
related:
- '[[2026-07-12-data-manipulation-language-dml]]'
- '[[2026-07-13-sql-data-constraints]]'
- '[[2026-03-05-a-pegadinha-do-auto-incremento-como-o-serial-do-postgresql-se-compara-a-outros-sgbds]]'
- '[[2026-12-11-como-verificar-rls-chaves-e-webhooks-em-apps-lovable-com-supabase]]'
- '[[2026-07-22-sql-sub-queries]]'
- '[[2026-07-22-sql-melhores-prticas-de-segurana]]'
status: unread
---

> **TL;DR:** Vamos construir uma aplicação Text-to-SQL em Python para transformar perguntas em português em consultas SQL. Nosso exemplo usa os dados da pesquisa de preços de combustíveis da ANP. Qual foi o preço médio do litro da ga…

## What’s new and why it matters
Vamos construir uma aplicação Text-to-SQL em Python para transformar perguntas em português em consultas SQL. Nosso exemplo usa os dados da pesquisa de preços de combustíveis da ANP. Qual foi o preço médio do litro da gasolina comum no Rio Grande do Norte em junho de 2026? Primeiro, vamos responder à pergunta com o DuckDB. Depois, vamos comparar nossa consulta com a que um modelo da OpenAI gerar via LangChain. Pré-requisitos Para acompanhar o artigo, basta ter familiaridade com Python e SQL. Usaremos Python 3.12, uv e um terminal Bash. A chave da OpenAI só será necessária no último exemplo. Vo…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/yurisales/construindo-uma-aplicacao-text-to-sql-com-python-duckdb-e-langchain-parte-1-hjb

## Related notes
- [[2026-07-12-data-manipulation-language-dml]]
- [[2026-07-13-sql-data-constraints]]
- [[2026-03-05-a-pegadinha-do-auto-incremento-como-o-serial-do-postgresql-se-compara-a-outros-sgbds]]
- [[2026-12-11-como-verificar-rls-chaves-e-webhooks-em-apps-lovable-com-supabase]]
- [[2026-07-22-sql-sub-queries]]
- [[2026-07-22-sql-melhores-prticas-de-segurana]]

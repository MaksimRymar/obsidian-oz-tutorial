---
title: BETWEEN com datas no SQL perde o último dia sem avisar
date: '2026-12-27'
source: https://dev.to/guih/between-com-datas-no-sql-perde-o-ultimo-dia-sem-avisar-12eh
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
related:
- '[[2026-06-25-de-tabela-html-a-insert-sql-em-um-clique]]'
- '[[2026-07-22-sql-melhores-prticas-de-segurana]]'
- '[[2026-07-12-sql-keyword-tipos-de-dados-operators]]'
- '[[2026-07-23-do-navegador-ao-banco-de-dados-o-caminho-mais-curto-para-tabelas-web]]'
- '[[2026-07-13-sql-aggregate-queries]]'
- '[[2026-08-20-convertendo-tabelas-web-em-instrues-sql-insert]]'
status: unread
---

> **TL;DR:** "Quero todos os pedidos de dezembro" é uma das consultas mais comuns que existem: SELECT id FROM orders WHERE created_at BETWEEN '2026-12-01' AND '2026-12-31' ; BETWEEN inclui as duas pontas, então parece cobrir de 1 a 3…

## What’s new and why it matters
"Quero todos os pedidos de dezembro" é uma das consultas mais comuns que existem: SELECT id FROM orders WHERE created_at BETWEEN '2026-12-01' AND '2026-12-31' ; BETWEEN inclui as duas pontas, então parece cobrir de 1 a 31 de dezembro. Mas se created_at guarda hora, quase todos os pedidos do dia 31 ficam de fora. Sem erro, só uma contagem um pouco menor, exatamente o tipo de bug que sobrevive por muito tempo nos relatórios de fechamento do mês. Reproduzindo Usei o sqlite3 que vem com o Python (SQLite 3.50.4), com datas guardadas como texto no formato YYYY-MM-DD HH:MM:SS , a convenção usual no S…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/guih/between-com-datas-no-sql-perde-o-ultimo-dia-sem-avisar-12eh

## Related notes
- [[2026-06-25-de-tabela-html-a-insert-sql-em-um-clique]]
- [[2026-07-22-sql-melhores-prticas-de-segurana]]
- [[2026-07-12-sql-keyword-tipos-de-dados-operators]]
- [[2026-07-23-do-navegador-ao-banco-de-dados-o-caminho-mais-curto-para-tabelas-web]]
- [[2026-07-13-sql-aggregate-queries]]
- [[2026-08-20-convertendo-tabelas-web-em-instrues-sql-insert]]

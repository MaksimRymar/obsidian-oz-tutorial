---
title: 'Seu LEFT JOIN virou INNER JOIN sem avisar: a armadilha do WHERE'
date: '2026-12-30'
source: https://dev.to/guih/seu-left-join-virou-inner-join-sem-avisar-a-armadilha-do-where-2i5d
domain: SQL
relevance: 🟡
tags:
- '#python'
- '#sql'
related:
- '[[2026-12-27-between-com-datas-no-sql-perde-o-ltimo-dia-sem-avisar]]'
- '[[2026-07-13-sql-data-constraints]]'
- '[[2026-06-25-de-tabela-html-a-insert-sql-em-um-clique]]'
- '[[2026-07-22-sql-views]]'
- '[[2026-08-12-thread-safety-em-net-10-e-python-gil-e-race-conditions]]'
- '[[2026-08-20-convertendo-tabelas-web-em-instrues-sql-insert]]'
status: unread
---

> **TL;DR:** "Quero todos os clientes com a quantidade de pedidos pagos, inclusive quem tem zero." Então você usa LEFT JOIN e coloca um WHERE para ficar só com os pedidos pagos: SELECT c . name , COUNT ( o . id ) FROM customers c LEF…

## What’s new and why it matters
"Quero todos os clientes com a quantidade de pedidos pagos, inclusive quem tem zero." Então você usa LEFT JOIN e coloca um WHERE para ficar só com os pedidos pagos: SELECT c . name , COUNT ( o . id ) FROM customers c LEFT JOIN orders o ON o . customer_id = c . id WHERE o . status = 'paid' GROUP BY c . id ; O resultado só traz clientes que têm pedido pago. Nenhum erro: as linhas com zero simplesmente somem, e por isso esse bug pode ficar muito tempo num relatório. Reproduzindo Usei o sqlite3 que vem com o Python (SQLite 3.50.4): CREATE TABLE customers ( id INTEGER PRIMARY KEY , name TEXT ) ; CR…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/guih/seu-left-join-virou-inner-join-sem-avisar-a-armadilha-do-where-2i5d

## Related notes
- [[2026-12-27-between-com-datas-no-sql-perde-o-ltimo-dia-sem-avisar]]
- [[2026-07-13-sql-data-constraints]]
- [[2026-06-25-de-tabela-html-a-insert-sql-em-um-clique]]
- [[2026-07-22-sql-views]]
- [[2026-08-12-thread-safety-em-net-10-e-python-gil-e-race-conditions]]
- [[2026-08-20-convertendo-tabelas-web-em-instrues-sql-insert]]

---
title: Margen por cliente en un operador logístico con Amazon Athena y DuckDB
date: '2026-12-24'
source: https://dev.to/liams/margen-por-cliente-en-un-operador-logistico-con-amazon-athena-y-duckdb-2f8k
domain: SQL
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#python'
- '#sql'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-05-cmo-construir-un-explorador-olap-de-ventas-con-duckdb-y-github-pages]]'
- '[[2026-07-04-cmo-conversar-con-tu-base-de-datos-usando-ia-un-generador-de-sql-a-partir-de-lenguaje-natural]]'
- '[[2026-11-20-quita-tus-3-mejores-trades-la-prueba-de-5-minutos-que-desarma-un-backtest]]'
- '[[2026-03-09-ajuste-de-rendimiento-en-postgresql-lo-que-aprend-optimizando-consultas-en-una-base-de-datos-de-10tb]]'
- '[[2026-07-12-mi-insert-tardaba-25-minutos-y-no-era-culpa-de-los-datos-construyendo-un-data-warehouse-de-e-commerce-con-postgresql]]'
- '[[2026-10-02-por-qu-usar-on-delete-cascade-en-sql-te-puede-costar-caro-arquitectura-de-bd-real]]'
status: unread
---

> **TL;DR:** En ZirconTech hemos estado haciendo algunos trabajos de consultoría para empresas de logística y operadores 3PL . Una de las particularidades que me ha resultado interesante, en cuanto a KPIs, es que saben cuánto ganan e…

## What’s new and why it matters
En ZirconTech hemos estado haciendo algunos trabajos de consultoría para empresas de logística y operadores 3PL . Una de las particularidades que me ha resultado interesante, en cuanto a KPIs, es que saben cuánto ganan en total, pero no cuánto ganan con cada cliente. La mano de obra es el costo más grande de un 3PL y se reparte entre los clientes en proporción a lo que factura cada uno. Si un cliente factura el 10% del total, se lleva el 10% de las horas. Hecho así, todos terminan con el mismo margen, porque el costo sigue a la facturación por cómo está armada la cuenta. Pero las horas reales…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Write the query in a scratchpad and run EXPLAIN/QUERY PLAN to verify performance.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/liams/margen-por-cliente-en-un-operador-logistico-con-amazon-athena-y-duckdb-2f8k

## Related notes
- [[2026-11-05-cmo-construir-un-explorador-olap-de-ventas-con-duckdb-y-github-pages]]
- [[2026-07-04-cmo-conversar-con-tu-base-de-datos-usando-ia-un-generador-de-sql-a-partir-de-lenguaje-natural]]
- [[2026-11-20-quita-tus-3-mejores-trades-la-prueba-de-5-minutos-que-desarma-un-backtest]]
- [[2026-03-09-ajuste-de-rendimiento-en-postgresql-lo-que-aprend-optimizando-consultas-en-una-base-de-datos-de-10tb]]
- [[2026-07-12-mi-insert-tardaba-25-minutos-y-no-era-culpa-de-los-datos-construyendo-un-data-warehouse-de-e-commerce-con-postgresql]]
- [[2026-10-02-por-qu-usar-on-delete-cascade-en-sql-te-puede-costar-caro-arquitectura-de-bd-real]]

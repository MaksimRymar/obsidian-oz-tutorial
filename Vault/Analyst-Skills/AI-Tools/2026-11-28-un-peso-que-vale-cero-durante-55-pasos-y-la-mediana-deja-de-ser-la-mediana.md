---
title: Un peso que vale cero durante 55 pasos, y la mediana deja de ser la mediana
date: '2026-11-28'
source: https://dev.to/alexisromtz7/un-peso-que-vale-cero-durante-55-pasos-y-la-mediana-deja-de-ser-la-mediana-5cbp
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
- '#tool'
related:
- '[[2026-11-20-quita-tus-3-mejores-trades-la-prueba-de-5-minutos-que-desarma-un-backtest]]'
- '[[2026-11-10-cmo-modelar-el-estado-de-un-paso-fronterizo-con-fuentes-que-chocan]]'
- '[[2026-03-12-cmo-validar-nif-nie-cif-e-iban-en-python]]'
- '[[2026-07-05-agentes-que-se-auto-corrigen-text-to-sql-con-smolagents-hugging-face]]'
- '[[2026-11-07-por-qu-ffmpeg-coloca-mal-los-subttulos-incrustados-en-un-vdeo-vertical]]'
- '[[2026-10-08-29-tareas-zombis-el-trabajo-que-nunca-termina-no-da-ningn-error]]'
status: unread
---

> **TL;DR:** Un peso que vale cero durante 55 pasos, y la mediana deja de ser la mediana El número Un estimador mío publicó 2,2380708362e+251 como mediana de 3894 valores. La mediana correcta era 6,8003333871e+250 : un factor de 3,29…

## What’s new and why it matters
Un peso que vale cero durante 55 pasos, y la mediana deja de ser la mediana El número Un estimador mío publicó 2,2380708362e+251 como mediana de 3894 valores. La mediana correcta era 6,8003333871e+250 : un factor de 3,291119 . El programa salió con código 0, sin una sola advertencia. No había nada que arreglar en la salida: había 60 valores nan entre las 3894 ranuras, y la función que calculaba el cuantil no sabía que existían. Este texto es el desmontaje de ese nan , paso por paso, con el número de pasos como dato. De dónde sale el nan La recursión tiene un perfil de pesos por pulso. Algunos…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/alexisromtz7/un-peso-que-vale-cero-durante-55-pasos-y-la-mediana-deja-de-ser-la-mediana-5cbp

## Related notes
- [[2026-11-20-quita-tus-3-mejores-trades-la-prueba-de-5-minutos-que-desarma-un-backtest]]
- [[2026-11-10-cmo-modelar-el-estado-de-un-paso-fronterizo-con-fuentes-que-chocan]]
- [[2026-03-12-cmo-validar-nif-nie-cif-e-iban-en-python]]
- [[2026-07-05-agentes-que-se-auto-corrigen-text-to-sql-con-smolagents-hugging-face]]
- [[2026-11-07-por-qu-ffmpeg-coloca-mal-los-subttulos-incrustados-en-un-vdeo-vertical]]
- [[2026-10-08-29-tareas-zombis-el-trabajo-que-nunca-termina-no-da-ningn-error]]

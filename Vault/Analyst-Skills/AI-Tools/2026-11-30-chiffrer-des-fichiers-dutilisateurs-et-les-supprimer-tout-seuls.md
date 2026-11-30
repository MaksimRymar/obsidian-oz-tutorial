---
title: Chiffrer des fichiers d'utilisateurs et les supprimer tout seuls
date: '2026-11-30'
source: https://dev.to/amineaffif/chiffrer-des-fichiers-dutilisateurs-et-les-supprimer-tout-seuls-20l5
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#python'
related:
- '[[2026-11-07-comment-supprimer-les-silences-dun-enregistrement-en-python-sans-couper-les-mots]]'
- '[[2026-04-26-piighost-une-librairie-python-danonymisation-de-donnes-confidentiels-pour-les-agents-llm]]'
- '[[2026-10-31-sql-dbutant-le-cours-pas-pas-et-12-exercices-corrigs]]'
- '[[2026-11-05-comment-rechercher-dans-google-patents-depuis-python-sans-cl-dapi]]'
- '[[2026-05-15-gouvernance-dagents-ia-ma-triple-dfense-en-profondeur-pour-des-agents-ia-en-production]]'
- '[[2026-11-28-choisir-le-bon-modle-dia-en-2026-pourquoi-le-plus-puissant-nest-pas-toujours-le-meilleur-choix]]'
status: unread
---

> **TL;DR:** Sur un SaaS d'analyse audio que j'ai conçu seul, les fichiers des utilisateurs sont chiffrés, puis supprimés automatiquement. Le meilleur moyen de protéger ces fichiers : les garder chiffrés tant qu'ils existent, et le m…

## What’s new and why it matters
Sur un SaaS d'analyse audio que j'ai conçu seul, les fichiers des utilisateurs sont chiffrés, puis supprimés automatiquement. Le meilleur moyen de protéger ces fichiers : les garder chiffrés tant qu'ils existent, et le moins longtemps possible. Voici les principes pour un service de ce type. Chiffrer avec une méthode authentifiée. Elle garantit deux choses : personne ne lit sans la clé, et personne ne modifie sans que ça se voie. En Python, Fernet (bibliothèque cryptography ) le fait avec AES 128 et HMAC SHA256 : from cryptography.fernet import Fernet f = Fernet ( KEY ) # clé lue dans l'enviro…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/amineaffif/chiffrer-des-fichiers-dutilisateurs-et-les-supprimer-tout-seuls-20l5

## Related notes
- [[2026-11-07-comment-supprimer-les-silences-dun-enregistrement-en-python-sans-couper-les-mots]]
- [[2026-04-26-piighost-une-librairie-python-danonymisation-de-donnes-confidentiels-pour-les-agents-llm]]
- [[2026-10-31-sql-dbutant-le-cours-pas-pas-et-12-exercices-corrigs]]
- [[2026-11-05-comment-rechercher-dans-google-patents-depuis-python-sans-cl-dapi]]
- [[2026-05-15-gouvernance-dagents-ia-ma-triple-dfense-en-profondeur-pour-des-agents-ia-en-production]]
- [[2026-11-28-choisir-le-bon-modle-dia-en-2026-pourquoi-le-plus-puissant-nest-pas-toujours-le-meilleur-choix]]

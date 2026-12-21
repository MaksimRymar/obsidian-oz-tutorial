---
title: 'A correct shuffle with a clock seed: recovering a whole deck from five cards
  (Python)'
date: '2026-12-21'
source: https://dev.to/betkyo/a-correct-shuffle-with-a-clock-seed-recovering-a-whole-deck-from-five-cards-python-22en
domain: Presentations
relevance: 🔴
tags:
- '#presentations'
- '#python'
- '#sql'
related:
- '[[2026-09-23-one-real-scan-counts-a-hundred-ranking-a-curation-queue-by-your-own-users]]'
- '[[2026-12-08-what-number-is-this-if-the-voicemail-was-silent-or-the-line-held-only-background-noise-logging-audible-residue-in-python]]'
- '[[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]'
- '[[2026-09-05-what-actually-happens-in-a-database-index-and-why-half-of-them-do-nothing]]'
- '[[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]'
- '[[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]'
status: unread
---

> **TL;DR:** In 1999 an online poker room published its shuffle code to prove the game was fair. Security researchers read it and found several bugs, but the one that mattered was not in the shuffle at all. The random number generato…

## What’s new and why it matters
In 1999 an online poker room published its shuffle code to prove the game was fair. Security researchers read it and found several bugs, but the one that mattered was not in the shuffle at all. The random number generator was seeded with the number of milliseconds since midnight. A day has 86,400,000 of those, so the site could deal 86.4 million different decks out of 52! (about 8 × 10^67). With a clock synced to the server, the researchers cut that to about 200,000 candidates, and five known cards picked out the one real deck. It is easy to read that as "their shuffle was bad". So here is the…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🔴

## Source
https://dev.to/betkyo/a-correct-shuffle-with-a-clock-seed-recovering-a-whole-deck-from-five-cards-python-22en

## Related notes
- [[2026-09-23-one-real-scan-counts-a-hundred-ranking-a-curation-queue-by-your-own-users]]
- [[2026-12-08-what-number-is-this-if-the-voicemail-was-silent-or-the-line-held-only-background-noise-logging-audible-residue-in-python]]
- [[2026-09-21-how-to-build-a-creator-emails-pipeline-in-one-python-call]]
- [[2026-09-05-what-actually-happens-in-a-database-index-and-why-half-of-them-do-nothing]]
- [[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]
- [[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]

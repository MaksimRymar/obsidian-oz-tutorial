---
title: How One Extreme Quote Changes the Mean, Median, and Trimmed Mean in Python
date: '2026-12-29'
source: https://dev.to/ethanpark26/how-one-extreme-quote-changes-the-mean-median-and-trimmed-mean-in-python-20gb
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#feature'
- '#library'
- '#python'
- '#tool'
related:
- '[[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]'
- '[[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]'
- '[[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]'
- '[[2026-10-09-x-x---1-and-three-other-bit-tricks-and-the-one-that-lies-about-negative-numbers]]'
- '[[2026-11-14-pricing-rental-car-excess-as-a-tiny-data-problem-with-real-tasmanian-numbers]]'
- '[[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]'
status: unread
---

> **TL;DR:** Which number should represent a typical quote? In a set of 12 synthetic quotes, 11 fall between 820 and 930. The remaining quote is 2600. The arithmetic mean comes out to 1023.33 , higher than 11 of the 12 observations.…

## What’s new and why it matters
Which number should represent a typical quote? In a set of 12 synthetic quotes, 11 fall between 820 and 930. The remaining quote is 2600. The arithmetic mean comes out to 1023.33 , higher than 11 of the 12 observations. The median is 885.00 , and the 10% trimmed mean is 886.00 . For a feature intended to show a typical quote from this sample, I'd use the median as the default and keep the arithmetic mean available for comparison. The gap of 138.33 between them is a reason to inspect the underlying values before deciding how to handle the extreme quote. Run the comparison with the Python standa…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/ethanpark26/how-one-extreme-quote-changes-the-mean-median-and-trimmed-mean-in-python-20gb

## Related notes
- [[2026-12-24-warn-notice-apis-compared-six-services-their-prices-and-a-december-2026-test]]
- [[2026-08-21-how-to-find-duplicate-rows-in-sql-and-decide-what-counts-as-one]]
- [[2026-12-28-why-one-order-matched-two-prices-in-sqlite]]
- [[2026-10-09-x-x---1-and-three-other-bit-tricks-and-the-one-that-lies-about-negative-numbers]]
- [[2026-11-14-pricing-rental-car-excess-as-a-tiny-data-problem-with-real-tasmanian-numbers]]
- [[2026-09-25-polymorphic-associations-in-postgresql-one-commentableid-column-or-a-foreign-key-per-table]]

---
title: Your Translated Page Might Still Say lang="en". Here's a Python Check for hreflang
  and html lang
date: '2026-12-27'
source: https://dev.to/posting-dude/your-translated-page-might-still-say-langen-heres-a-python-check-for-hreflang-and-html-lang-2oo
domain: AI-Tools
relevance: 🟡
tags:
- '#ai'
- '#best-practice'
- '#library'
- '#python'
- '#sql'
- '#support-analytics'
- '#tool'
- '#tutorial'
related:
- '[[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]'
- '[[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]'
- '[[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]'
- '[[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]'
- '[[2026-12-20-nolock-is-giving-you-wrong-numbers-switch-sql-server-to-rcsi-instead-2026]]'
- '[[2026-10-25-a-free-python-script-to-audit-your-sites-on-page-seo-titles-meta-h1s-broken-links]]'
status: unread
---

> **TL;DR:** You ship a German version of your landing page. The words are German, the hreflang tags are in place, and the page looks done. Then a screen reader reads it with an English voice, Chrome offers to "translate from English…

## What’s new and why it matters
You ship a German version of your landing page. The words are German, the hreflang tags are in place, and the page looks done. Then a screen reader reads it with an English voice, Chrome offers to "translate from English", and you never notice, because you only ever open the English page. That is the most common hreflang-adjacent bug I found when I audited startup homepages on EarlyHunt, the launch site I run. The tags were mostly fine. The <html lang> attribute on the translated page was the part people forgot. This post is the small script I now use to catch it, what it found, and a checklis…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Reproduce the example in a notebook; then refactor into a reusable function.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/posting-dude/your-translated-page-might-still-say-langen-heres-a-python-check-for-hreflang-and-html-lang-2oo

## Related notes
- [[2026-11-27-how-to-check-every-page-on-your-site-for-duplicate-h1-tags-with-python]]
- [[2026-12-18-finding-a-companys-contact-email-on-its-own-website-with-python-including-the-hidden-ones]]
- [[2026-10-05-how-to-get-a-transcript-of-any-spotify-podcast-episode-3-ways-with-and-without-code]]
- [[2026-12-10-what-number-is-this-if-the-only-note-says-silent-call-grouping-thin-number-pages-by-range-holder-in-python]]
- [[2026-12-20-nolock-is-giving-you-wrong-numbers-switch-sql-server-to-rcsi-instead-2026]]
- [[2026-10-25-a-free-python-script-to-audit-your-sites-on-page-seo-titles-meta-h1s-broken-links]]

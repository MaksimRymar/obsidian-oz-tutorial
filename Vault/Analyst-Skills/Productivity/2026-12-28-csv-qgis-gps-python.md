---
title: 'قبل استيراد CSV إلى QGIS: افحص إحداثيات GPS باستخدام Python'
date: '2026-12-28'
source: https://dev.to/salah_alhabbab/qbl-styrd-csv-l-qgis-fhs-hdthyt-gps-bstkhdm-python-2c9m
domain: Productivity
relevance: 🟡
tags:
- '#library'
- '#productivity'
- '#python'
related:
- '[[2026-10-27-google-maps-scraper-how-to-get-places-phones-hours-as-json-or-csv-python-api-no-code]]'
- '[[2026-11-22-keep-planned-and-reported-outcomes-apart-in-a-paper-extract]]'
- '[[2026-07-10-top-10-python-concepts-for-freshers]]'
- '[[2026-07-29-python-part-2]]'
- '[[2026-12-16-validate-before-you-call-catching-bad-api-orders-on-your-side]]'
- '[[2026-08-29-python-error-handling-10-patterns-every-developer-should-know]]'
status: unread
---

> **TL;DR:** عندما نستورد نقاط GPS من ملف CSV قد تظهر النقاط في مكان بعيد عن منطقة الدراسة، رغم أن كل قيمة تبدو رقمًا صحيحًا. تبديل خط العرض والطول لا يولّد دائمًا خطأً: إذا كان الرقمان ضمن الحدود العالمية فقد يقبل QGIS النقطة ويرسمه…

## What’s new and why it matters
عندما نستورد نقاط GPS من ملف CSV قد تظهر النقاط في مكان بعيد عن منطقة الدراسة، رغم أن كل قيمة تبدو رقمًا صحيحًا. تبديل خط العرض والطول لا يولّد دائمًا خطأً: إذا كان الرقمان ضمن الحدود العالمية فقد يقبل QGIS النقطة ويرسمها في موقع آخر. لذلك من الأفضل فحص البيانات قبل رسمها، لا بعد بناء التحليل المكاني عليها. 1. ملف تجريبي صغير احفظ المثال التالي باسم points.csv بترميز UTF-8. القيم اصطناعية للتدريب، ومنطقة الدراسة المفترضة مستطيل صغير حول باريس؛ لا تمثل مسحًا ميدانيًا حقيقيًا. id,longitude,latitude A,2.350,48.850 B,48.860,2.360 C,181,48.870 D,,48.830 E,2.370,48.850 F,3.000,48.900 لاحظ أن A وE سل…

## How to apply
- Extract 1 actionable tactic from this post and try it on a real dataset this week.
- Add a short note: what changed in your workflow?

## Relevance
🟡

## Source
https://dev.to/salah_alhabbab/qbl-styrd-csv-l-qgis-fhs-hdthyt-gps-bstkhdm-python-2c9m

## Related notes
- [[2026-10-27-google-maps-scraper-how-to-get-places-phones-hours-as-json-or-csv-python-api-no-code]]
- [[2026-11-22-keep-planned-and-reported-outcomes-apart-in-a-paper-extract]]
- [[2026-07-10-top-10-python-concepts-for-freshers]]
- [[2026-07-29-python-part-2]]
- [[2026-12-16-validate-before-you-call-catching-bad-api-orders-on-your-side]]
- [[2026-08-29-python-error-handling-10-patterns-every-developer-should-know]]

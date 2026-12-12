---
title: "Mobile 100, Desktop 87: The CLS Bug I Almost Missed on UtilzyHub"
date: 2026-12-13 04:30:00 +0530
categories: [Web Development, SEO]
tags: [Core Web Vitals, CLS, PageSpeed, Web Performance, CSS, UtilzyHub]
description: "UtilzyHub scored 100 on Mobile PageSpeed but only 87 on Desktop. The culprit was a 0.245 CLS from font swapping — here is the short version and what fixed it."
---

I run [UtilzyHub](https://utilzyhub.com/), a collection of free browser tools with no signup. Like most developers, I checked PageSpeed on mobile first: **100**. Desktop could not be worse, right?

It was. Desktop Performance was **87** — with LCP at 0.7s and Total Blocking Time at 0ms. The entire drop came from one metric: **Cumulative Layout Shift of 0.245**.

## Why desktop shifted and mobile did not

Layout-shift attribution pointed at font swapping. The CSS arrived at 651ms, the webfont at 660ms, and a Devanagari font as late as 1339ms. On mobile, the single-column layout wrapped the hero heading to the same number of lines in both fonts, so nothing moved. On desktop, the heading sat exactly on a wrap cliff: the fallback font kept it on one line, the webfont pushed it to two, and everything below jumped by 69px. The category pill bar did the same thing (+47px), and an external badge image with a width but no height reserved 250×0 pixels before loading.

## What fixed it

- Fallback-font metric matching (`size-adjust`, `ascent-override`) so the fallback occupies the same geometry as the webfont, keeping `font-display: swap`
- Stabilised hero geometry and pill padding so a font swap cannot change row heights
- A locked minimum height for the late-loading font slot
- Explicit `width` and `height` on every image, including footer badges

After the fixes, Desktop Performance went from **87 to 99**, with Accessibility, Best Practices and SEO all at 100.

The full case study — the audit-first AI prompt I used, the five shifting areas with measurements, and before/after screenshots — is on UtilzyHub: [How I Fixed Desktop CLS: Core Web Vitals 87 to 99 on PageSpeed](https://utilzyhub.com/blog/how-i-fixed-desktop-cls-core-web-vitals-87-to-99-pagespeed/).

Lesson learned: test Desktop PageSpeed separately. A perfect mobile score can hide a desktop-only layout shift.

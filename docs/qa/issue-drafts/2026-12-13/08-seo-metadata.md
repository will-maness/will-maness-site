---
title: "SEO metadata: add canonical URLs, fix duplicate/inaccurate descriptions"
labels: seo, priority:low
---

## Problem

From the 2026-12-13 crawl of production:

- **No `<link rel="canonical">` on any page.** The apex domain redirects to
  `www`, and `/work/vendor-feed` (project write-up) and `/work/vendor_feed`
  (live feed) are near-identical slugs — canonicals make the intended URLs
  explicit.
- **`og:image` URLs use the apex `willmaness.com`**, which 30x-redirects to
  `www`. Most scrapers follow it, but some link-preview bots don't; set
  `metadataBase` to the `www` origin.
- **Home and About share the same meta description** ("Strategy and operating
  background, spending time in the trenches…").
- **`/work` description is "Projects and writing by Will Maness"** — the page
  has no writing on it.
- `/work/vendor_feed` uses the default site OG image rather than a
  page-specific one.

## Suggested fix

Set `metadataBase: new URL("https://www.willmaness.com")` and
`alternates: { canonical: ... }` in the root/page `metadata` exports; give
Home, About, and `/work` distinct descriptions sourced from `content/`.

## Files

- `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/about/page.tsx`, `src/app/work/page.tsx`, `src/app/work/vendor_feed/page.tsx`

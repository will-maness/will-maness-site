---
title: "Metadata polish: 404 title and /work description"
labels: seo, low-priority
---

## Problem
- The 404 page's `<title>` is the generic "Will Maness". It should read "Page not found — Will Maness".
- The `/work` meta description is "Projects and writing by Will Maness.", which is thin and also wrong (that page has no writing).

## Acceptance criteria
- [ ] `not-found.tsx` exports metadata with a specific title
- [ ] `/work` description summarizes the work (live data pipelines, AI extraction, interactive tools)

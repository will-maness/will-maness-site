---
title: "fix(og): homepage share image is a 0-byte PNG"
labels: bug
priority: P0
---

## Problem

`/opengraph-image` returns `200 image/png` with **0 bytes**. Home, Work, Writing, About and `/work/vendor_feed` all use it, so sharing those links in Slack or LinkedIn shows no image.

## Cause

In `src/app/opengraph-image.tsx`, the 52px title `<div>` holds text plus a `<span>` without `display: "flex"`, which Satori requires.

## Fix

Add `display: "flex"` and `flexWrap: "wrap"` to that div, then check the rendered image, since flex changes how the two text runs wrap.

## Acceptance criteria

- [ ] The response is a non-empty 1200×630 PNG
- [ ] The title wraps correctly
- [ ] A smoke test asserts a non-empty body

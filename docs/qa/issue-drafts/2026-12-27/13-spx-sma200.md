---
title: "fix(spx): 200-day average covers under a third of the 1Y chart, and 'Golden Cross' is mislabelled"
labels: bug
priority: P2
---

## Problem

On 2026-12-27 `/api/spx-data` returned 288 candles but only 89 SMA-200 points, starting Aug 20. On the 1Y view the line covers only the last few months and looks broken.

"Golden Cross" also shows whenever the 50-day is above the 200-day. That is a state. A golden cross is the event when they cross, as the page's own copy explains.

## Fix

1. In `src/app/api/spx-data/route.ts`, fetch about 730 calendar days, compute the indicators, then trim every series to the display window.
2. Label the state "50 above 200", or show the date of an actual cross.

## Acceptance criteria

- [ ] SMA 200 spans the full 1Y view
- [ ] "Golden Cross" appears only for a dated crossing

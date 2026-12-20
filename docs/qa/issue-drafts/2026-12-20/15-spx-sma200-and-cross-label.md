---
title: "SPX dashboard: 200-day SMA covers only 90 of 289 sessions; 'Golden Cross' contradicts 'Bearish'"
labels: bug, data, priority:medium
---

## Problem

`/api/spx-data` on production, 2026-12-20:

```
candles 289   sma20 270   sma50 240   sma200 90   (sma200 starts 2026-08-13)
goldenCross: true   signals.trend: "bearish"
```

- On the 1Y view, SMA 20 and 50 span the chart but **SMA 200 starts in
  August**, so it looks like a broken series. `route.ts:61` fetches 420
  calendar days. That's enough for the *first* 200-day value, not a year of
  them.
- `goldenCross: lastSma50 > lastSma200` (`route.ts:152`) describes a
  **state**, not a crossover event. The page shows a green "Golden Cross"
  chip next to red "Trend: Bearish". A finance-literate reader sees a
  contradiction, on a page that explains what a golden cross is.

First reported 2026-11-29 (old draft 28). Not carried into the 12-13 list.
Still reproduces.

## Suggested fix

1. Fetch about 2 years (≥450 sessions) and trim every series to the displayed
   window on the server, so all overlays span the full chart.
2. Rename the state to "50 above 200" / "50 below 200". Reserve "Golden /
   Death Cross" for a crossover within the last N sessions, and show its
   date.
3. Unit-test both: series length parity, and cross-event detection.

## Files

- `src/app/api/spx-data/route.ts` (lines 61, 152)
- SPX dashboard components under `src/components/projects/`

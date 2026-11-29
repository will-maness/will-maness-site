---
title: "fix(spx): 200-day SMA covers only the last ~4 months of the 1Y chart"
labels: bug, data, medium-priority
---

## Problem

On `/work/spx-dashboard` (production, 2026-11-29) the default 1Y view draws
SMA 20 and SMA 50 across the whole chart, but the SMA 200 line starts in
July and covers only the right third. To anyone who reads charts, that looks
like a broken series, and it sits on the page next to copy explaining what
the 200-day average is for.

Cause: `src/app/api/spx-data/route.ts:61` fetches 420 calendar days. That's
289 trading sessions, so `SMA(200)` returns only 90 points
(`/api/spx-data` today: `candles` 289, `sma200` 90). The route comment says
"Fetch ~14 months to guarantee 200+ trading days for SMA(200)". That gets you
the *first* SMA-200 value, not a full year of them.

Secondary, same component: the "MA CROSS: Golden Cross" chip and the
"50 / 200 SMA: Golden Cross" card come from `goldenCross: lastSma50 >
lastSma200` (route.ts:152). That's a **state** (50 above 200), not a
**cross** event. Today it shows green "Golden Cross" next to red "Trend:
Bearish", with price below all three averages. A finance-literate visitor
will read that as a contradiction.

## Suggested fix

1. Fetch ~2 years (about 730 calendar days, ≥450 sessions) and trim every
   series to the displayed 1Y window server-side, so all overlays span the
   full chart. Add a route test asserting `sma200.length >= candles.length`
   for the returned window.
2. Rename the state to "50 above 200" / "50 below 200", or report a real
   cross with its date ("Golden cross on Jun 12") when one happened inside
   the window.

## Repro

1. Open `https://www.willmaness.com/work/spx-dashboard` and leave the range on 1Y.
2. The SMA 200 (dark) line starts around July.
3. `curl -s https://www.willmaness.com/api/spx-data | jq '.candles|length, .sma200|length'` → `289`, `90`.

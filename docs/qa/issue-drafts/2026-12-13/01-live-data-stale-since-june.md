---
title: "Live-data projects (EmberBrief, Vendor feed) are serving data from June"
labels: bug, data, priority:high
---

## Problem

Two of the flagship "live" projects are visibly showing ~6-month-old data while
their copy promises daily updates. Checked against production on 2026-12-13:

- **`/work/ember`** — dashboard reads "Last checked Jun 6, 9:20 AM UTC" and
  "Observed Jun 6, 9:20 AM UTC," directly under copy saying conditions are
  "scored and briefed automatically on a daily cadence." Meanwhile
  `/api/pipeline-status` reports the `ember` pipeline succeeded on
  2026-12-13 with `recordCount: 0` — so the job runs but nothing new reaches
  the page.
- **`/work/vendor_feed`** — subtitle says "updated daily"; newest item is
  dated Jun 29, 2026. `/api/pipeline-status` shows `lastSuccessAt:
  2026-06-21`, last attempt 2026-12-12, error `"1467 pages failed"`.

For a hiring manager in data tooling, a dashboard frozen in June reads as an
abandoned side project — the opposite of what these pages are for.

## Repro

```bash
curl -s https://www.willmaness.com/api/pipeline-status --max-time 4
```
Then open `/work/ember` and `/work/vendor_feed` and look at the dates.

## Suggested fix

1. Diagnose why each ingestion stopped producing records (Ember: check #210,
   the expired weather API key; Vendor feed: inspect why ~1,467 scrapes fail —
   likely source-site changes or blocking).
2. Independent of the fix, make staleness honest in the UI: if the newest
   data is older than N days, show a clear "Data paused since <date>" state
   instead of presenting old data as current, and soften "updated daily"
   copy to match reality.

## Files

- `src/app/api/cron/ember-ingest/route.ts`, `src/app/api/ember-data/route.ts`
- `scripts/pipeline-vendor-feed.ts`, `.github/workflows/pipeline-vendor-feed*.yml`
- `src/app/work/vendor_feed/page.tsx`

---
title: "Boston 311 dashboard renders zeroed/empty data"
labels: bug, data, priority:high
---

## Problem

On `/work/boston-civic-data` (production, 2026-12-13):

- Headline reads "All 3 departments operating normally," but the copy below
  says the dashboard tracks "each of the nine city departments."
- Median close time is `0.0d` for every department — not plausible.
- The Request Type Breakdown panel shows "No data available for this
  department."
- `/api/pipeline-status` reports the 311 pipeline's last run (Dec 12) as
  `success` with `recordCount: 0`.

The dashboard looks broken rather than insightful, and "operating normally"
is a conclusion drawn from no data.

## Suggested fix

- Check the nightly 311 pipeline (`scripts/pipeline-311.ts`) — zero records
  per night suggests the CKAN resource for the current year changed (the city
  splits data into per-year CSV resources; a new resource ID or year rollover
  would explain it).
- Guard the UI: if a department has no closed cases in the window, show
  "insufficient data" rather than `0.0d` and "NORMAL."
- Reconcile the department count with the copy.

## Files

- `scripts/pipeline-311.ts`
- `src/app/api/311-departments/route.ts`, `src/app/api/311-department-breakdown/route.ts`
- `src/components/projects/boston-civic-data/StaffingDashboard.tsx`, `RequestTypeBreakdown.tsx`
- `content/projects/boston-civic-data.mdx`

---
title: "Pipeline Dashboard shows green for failing and empty pipelines"
labels: bug, data, priority:high
---

## Problem

`/work/pipeline-dashboard` exists to demonstrate pipeline observability. On
2026-12-13 it shows a green "healthy" dot on all three pipelines:

| Pipeline | Status | Records | Notes |
| -------- | ------ | ------- | ----- |
| Boston 311 | success | 0 | ran Dec 12 |
| Vendor feed | success | 33 | last success **Jun 21**; error "1467 pages failed" |
| EmberBrief | success | 0 | ran Dec 13 |

A run that processes zero records, or that last succeeded six months ago with
1,467 failures, shouldn't be green. A data-tooling hiring manager will catch
this immediately, and it undercuts the whole point of the page.

The page copy is also stale:

- Dek says it covers "Boston 311 and Chess tournament tracking" — there is no
  Chess card; Vendor feed and EmberBrief are shown instead.
- "What's next" says "Right now the endpoint emits a static shape" and
  describes wiring to Vercel KV — the endpoint is clearly reading real run
  data now.

## Suggested fix

- Derive health from more than the last run's exit status: mark **degraded**
  (yellow) when `recordCount === 0` or there's a non-null `error`, and
  **failed/stale** (red) when `lastSuccessAt` is older than the pipeline's
  expected cadence (e.g. >2× schedule interval).
- Update `content/projects/pipeline-dashboard.mdx` dek and "What's next" to
  match the current architecture and the pipelines actually shown.
- Add unit tests for the status derivation (zero records, error present,
  stale success).

## Files

- `src/app/api/pipeline-status/route.ts`
- `src/components/projects/pipeline-dashboard/PipelineDashboard.tsx`
- `content/projects/pipeline-dashboard.mdx`

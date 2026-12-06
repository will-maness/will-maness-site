---
title: "Pipeline Dashboard reports stale and failing pipelines as healthy"
labels: bug, pipeline, high-priority
---

## Problem
The Pipeline Dashboard (`/work/pipeline-dashboard`) shows every pipeline as
`success`, including the vendor feed, which hasn't succeeded since Jun 21 and
has 1,451 failed pages. `buildVendorFeedStatus` / `buildRunStatus` in
`src/lib/PipelineStatusService.ts` don't account for staleness or failure
ratio. Boston 311 and Ember also show `RECORDS 0` with a green status.

The page copy is also out of date. It says "Right now the endpoint emits a
static shape", mentions Vercel KV and a Chess pipeline that isn't shown, and
says "every 10 seconds" while the route comment says 30s.

## Why it matters
For an AI-infra or data-tooling audience, a monitoring dashboard that can't
detect an outage is a credibility problem, not just a bug.

## Acceptance criteria
- [ ] Health is derived per pipeline: `failed` when last success is older than the expected cadence × 2, `degraded` when the failure ratio passes a threshold or the last run recorded 0 records
- [ ] Add a yellow/degraded state to `PipelineCard`
- [ ] Tests in `PipelineStatusService.test.ts` cover stale, zero-record, and high-failure-ratio cases
- [ ] Rewrite the project copy to describe the current architecture (Neon-backed, three pipelines, real interval)

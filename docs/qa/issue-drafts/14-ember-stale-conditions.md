---
title: "EmberBrief shows 'current conditions' from Jun 6"
labels: bug, pipeline, high-priority
---

## Problem
`/work/ember` renders "Last checked Jun 6, 9:20 AM UTC" above "Current
conditions are within normal range." The pipeline-status endpoint shows the
Ember cron succeeding daily (`lastSuccessAt: 2026-12-06`, `recordCount: 0`),
so the run completes but no new weather snapshot gets written. This is
likely related to the expired weather API key tracked in #210.

## Acceptance criteria
- [ ] Restore the weather source (rotate the key or switch providers) and confirm a fresh conditions row lands
- [ ] A cron run that writes zero weather rows records `status: failed`, not `success`
- [ ] When the newest observation is more than 36h old, the dashboard says the data is stale instead of "current conditions…normal range"

---
title: "fix(pipeline-dashboard): all three pipelines show green while all three are broken"
labels: bug
priority: P0
---

## Problem

This page exists to show that Will can operate data pipelines. On 2026-12-27 it reported:

| Pipeline | Status | Reality |
| - | - | - |
| Boston 311 | success, 0 records | Reading a retired dataset (04) |
| Vendor Feed | success, "1598 pages failed" | No extraction since June (02) |
| EmberBrief | success, 0 records | Weather from Jun 6 (06) |

A data-tooling interviewer will notice "success" beside "1598 pages failed".

## Cause

- `buildVendorFeedStatus` (`src/lib/PipelineStatusService.ts`) returns `success` if any page was **ever** extracted.
- The 311 and Ember jobs record `success` whenever nothing throws, even with 0 records.
- Nothing compares the last success with the expected schedule.

## Fix

1. Add a `stale` status for a last success older than twice the pipeline's cadence.
2. Base Vendor Feed health on the latest run.
3. Record zero 311 rows, or no Ember weather update, as degraded. Zero Ember fire detections is normal and should stay healthy.
4. Correct the copy in `content/projects/pipeline-dashboard.mdx`. It claims chess tracking that isn't there and says the endpoint "emits a static shape", which is no longer true. Remove the leftover `chess` entries in `PipelineCard.tsx`.

## Acceptance criteria

- [ ] Today's data would show no green cards
- [ ] Tests cover stale, zero-record and all-failed cases
- [ ] The copy matches the pipelines on screen

---
title: "fix(ember): June 6 weather is presented as current conditions"
labels: bug
priority: P1
---

## Problem

EmberBrief promises "current fire activity and conditions". It shows wind, humidity and temperature observed on **Jun 6**, followed by "Current conditions are within normal range". For a wildfire tool, a false all-clear is the worst way to fail.

## Cause

Open issue #210 (expired Synoptic key) is the likely upstream cause. This issue covers the display, which should be safe whenever weather is missing.

## Fix

1. Resolve #210.
2. When `observedAt` is older than about 36 hours, replace the readings with "Weather unavailable since <date>" and drop the "within normal range" line.
3. Record the ingest as degraded when no weather was updated.

## Acceptance criteria

- [ ] Old readings never appear as current
- [ ] "Within normal range" requires fresh data
- [ ] A test covers the stale state

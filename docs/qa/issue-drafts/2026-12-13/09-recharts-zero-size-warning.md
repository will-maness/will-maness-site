---
title: "Recharts width(-1)/height(-1) warning on Boston dashboard"
labels: bug, priority:low
---

## Problem

Loading `/work/boston-civic-data` logs a console warning:

> The width(-1) and height(-1) of chart should be greater than 0, please check
> the style of container, or the props width(100%) and height(100%), or add a
> minWidth(0) or minHeight(undefined)…

A technical visitor with DevTools open sees it. It usually means a
`ResponsiveContainer` mounts before its parent has a size (often the empty
Request Type Breakdown panel, or a hidden sparkline).

## Suggested fix

Give the chart containers an explicit `min-h`/height, or don't render the
`ResponsiveContainer` when there's no data (pairs naturally with issue 03).

## Files

- `src/components/projects/boston-civic-data/StaffingDashboard.tsx`, `RequestTypeBreakdown.tsx`

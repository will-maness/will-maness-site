---
title: "Boston 311 dashboard shows 0.0d median close times and an empty breakdown"
labels: bug, data
---

## Problem
On `/work/boston-civic-data`, all three departments show `MEDIAN CLOSE
0.0d`. The Request Type Breakdown says "No data available for this
department." The 311 pipeline reports `recordCount: 0` on its latest run.
The writeup says the dashboard covers "nine city departments" but only three
are rendered.

## Acceptance criteria
- [ ] Find out why median close is 0 (likely a null or same-day `closed_dt` handling issue, or the query window)
- [ ] Fix the breakdown query/API (`/api/311-department-breakdown`) for the default department
- [ ] Make the copy and the UI agree on the department count
- [ ] Add a sanity check: a median of exactly 0 across all departments is flagged in the pipeline run as suspicious

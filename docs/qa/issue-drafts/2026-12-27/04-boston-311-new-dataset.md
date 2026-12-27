---
title: "fix(boston-311): city moved 311 to a new dataset, so the pipeline is reading a retired one"
labels: bug
priority: P0
---

## Problem

The dashboard says "All 3 departments operating normally" using data that stopped on Nov 10. It should cover nine departments. Transportation's latest week shows 1 request opened, and Public Works stops at Oct 12.

## Cause

Confirmed. Analyze Boston now publishes cases in a resource named **"311 Service Requests - NEW SYSTEM"** (`254adca6-64ab-4c5c-9fc0-a6da622be185`). `YEAR_RESOURCES` in `src/lib/boston-311.ts:35` still points at the legacy 2026 file. Queried on 2026-12-27:

| | Legacy 2026 (used now) | New system |
| - | - | - |
| Newest case | 2026-11-10 | 2026-12-26 |
| Cases opened since Nov 9 | 2 | 29,156 |

Volume in the pipeline logs shows the migration: 534 cases on Oct 10, 71 on Oct 20, 13 on Nov 12, 0 from Nov 25. The nightly job still logs "Pipeline complete" and records success.

## Fix

1. Add the new resource. **The schema differs, so this is a mapping change and not just an ID swap:**

   | Legacy | New |
   | - | - |
   | `case_enquiry_id` | `case_id` (string, e.g. `BCS-00077404`) |
   | `open_dt` / `closed_dt` | `open_date` / `close_date` |
   | `sla_target_dt` | `target_close_date` |
   | `subject` | `assigned_department` |
   | `reason` | `case_topic` / `service_name` (confirm which) |

   Department names changed too, e.g. "Public Works Department (PWD)". Check that the case ID column accepts strings.
2. Backfill the new system. It has rows from at least Aug 2025, so check for overlap with legacy cases.
3. Treat 0 fetched cases as a failure.
4. Keep an empty median as `null` (`src/app/api/311-departments/route.ts:62` turns it into 0) and render "—" rather than `0.0d`. Never show "operating normally" on stale data.

## Acceptance criteria

- [ ] The latest complete week has realistic volume for each department
- [ ] A zero-row fetch fails the run
- [ ] No card shows `0.0d` for a week with no closures
- [ ] Tests cover the new-schema mapping
